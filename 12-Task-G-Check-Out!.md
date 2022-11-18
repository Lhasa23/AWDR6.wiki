
## 迭代 G1：捕获一个订单


### 创建订单捕获表单

现在我们已经有了需要的数据表和 model，我们可以开始结账流程了。首先，需要在购物车添加一个 Checkout 按钮。点击按钮会创建一个新订单，那么按钮就要链接到 order controller 的 `new` action：

```erb
<!-- app/views/carts/_cart.html.erb -->
<article>
  <% if notice %>
    <aside id="notice"><%= notice %></aside>
  <% end %>
  <h2>Your Cart</h2>
  <table>
    <%= render(cart.line_items) %>
    <tfoot>
      <tr>
      <th colspan="2">Total:</th>
      <td class="price"><%= number_to_currency(cart.total_price) %></td>
      </tr>
    </tfoot>
  </table>
  <div class="actions">
    <%= button_to 'Empty cart', cart,
        method: :delete,
        data: { confirm: 'Are you sure?' } %>
    <%= button_to 'Checkout', new_order_path,
        method: :get,
        class: "checkout"%>
  </div>
</article>
```

我们首先要做的就是检查购物车中有商品存在。这就要求我们可以正确进入购物车。更进一步的话，就在创建订单之前检查购物车状态：

```ruby
# app/controllers/orders_controller.rb
class OrdersControler < ApplicationController
  include CurrentCart
  before_action :set_cart, only: [:new, :create]
  before_action :ensure_cart_isnt_empty, only: :new
  before_action :set_order, only: [:show, :edit, :update, :destroy]
  
  # ...
  
  private
  
  def ensure_cart_isnt_empty
    if @cart.line_items.empty?
      redirect_to store_index_url, notice: 'Your cart is empty'
    end
  end
end
```

如果购物车为空，页面会重定向回 store 首页，返回刚刚操作失败的提示信息。这会防止用户直接被导航到结账页面然后被创建一个空订单。注意我们把这个处理函数作为例外情况写入了 `before_action` 函数。这样可以让主要的函数流程保持逻辑干净。

然后我们为 `requires item in cart` 添加一个测试，同时也要修改已有的 `should get new` 测试来保证购物车包含一个商品：

```ruby
# test/controllers/orders_controller_test.rb
test "requires item in cart" do
  get new_order_url
  assert_redirected_to store_index_path
  assert_equal flash[:notice], 'Your cart is empty'
end

test  "should get new" do
  post line_items_url, params: { product_id: products(:ruby).id }
  
  get new_order_url
  assert_reponse :success
end
```

现在我们想要让 `new` action 给用户展示一个表单，提示他们来输入一些信息并发送给 `orders` 表：用户名，地址，email 以及支付方式。这意味着我们的 Ruby 模板要包含一个表单。表单的输入框要与 Rails model 对象的对应属性相链接，因此我们需要在 `new` action 中创建一个新的 model 对象并把相应的输入依次赋值进来。

与 HTML 表单一样，有一个小技巧是预先为表单对应字段设置一些初始值，如果用户直接点击提交按钮就提取这些值填入对应字段中。

在 controller 中，`order` 变量是对一个新的 `Order` model 的引用的对象。上面那个小技巧的原理就是对 `order` 对象的值来进行填充。就目前而言，这还不能成功，因为一个新生成的 model 对象的所有字段都是空的。然而还是要考虑通常情况。比如，我们可能要编辑一个已存在的订单；或者可能用户输入的信息校验失败。在这些情况下，我们就希望展示表单页的同时能够展示出来任何已存在值的字段。为了保持逻辑的一致性，初始化 `order` 空对象后就给它传入初始值。这样一来 view 层逻辑也可以默认永远有合法可用的 model 对象。然后，当用户点击提交按钮时，我们希望用户填入表单的新值被发送给后端并保存下来。

幸运的是，Rails 的机制让这一过程没有看起来这么难。它为我们提供了很多关于表单的 helper 函数。这些 helper 函数整合了表单处理，实现了 controller 和 model 之间的交互。在写出最终实现代码之前，先来看一个使用 demo：

```erb
<%= form_with(model: order, local: true) do |form| %>
  <p>
    <%= form.label :name, "Name:" %>
    <%= form.text_field :name, size: 40 %>
  </p>
<% end %>
```

这段代码做了两个很厉害的事情。首先第一行的 `form_with()` 函数设置了一个 HTML 表单并链接了对应的 Rails 路由和 model。第一个参数 `model: order`，告知了 helper 表单项字段命名和发送表单数据回 controller 时使用了哪个实例对象。第二个参数告知了 Rails 不要通过 Ajax 发送表单（默认情况下都是通过 Ajax 发送）。

第二个强大的功能是创建表单项的方式。你可以看到 `form_with()` 中设置了一个 Ruby 代码块（最后一行用 `end` 关键字就是标志）。这个代码块中，你可以放入普通的模板元素（比如 `<p>` 标签）。但是你也可以使用代码块参数（本例中的 `form.xxx`）来生成表单。我们使用 `text_field()` 和 `label()` 分别生成文本输入框和描述标签。因为文本输入框是由 `form_with` 自动构建的，所以它的值会自动与 `order` 对象相关联。这种关联意味着提交表单时会自动设置好正确的 `name` 值并传递到对应的 controller，而且如果 model 中设置了任何初始值也会被预填充到表单中。

所有这些关系看起来可能会令人疑惑。最重要的是要记住 Rails 需要知道表单对应的 model 的字段名和字段值。而 `form_with` 和各种表单项 helper 函数（比如 `text_field`）的结合使用会给予 Rails 上述信息。具体关系表示如下图：

![](images/12/12-1.png)

现在我们可以更新表单模板了，用于获取用户订单详细信息。它会被 order controller 的 `new` action 触发，也就是说这个模板将被命名为 *new.html.erb*，文件放在 *app/views/orders* 目录下：

```erb
<!-- app/views/orders/new.html.erb -->
<section class="depot_form">
  <h1>Please Enter Your Details</h1>
  <%= render 'form', order: @order %>
</section>
```

这个模板文件使用了局部模板 *_form.html.erb*：

```erb
<!-- app/views/orders/_form.html.erb -->
<%= form_with(model: order, local: true) do |form| %>
  <% if order.errors.any? %>
    <div id="error_explanation">
      <h2><%= pluralize(order.errors.count, "error") %>
      prohibited this order from being saved:</h2>
      
      <ul>
        <% order.errors.full_messages.each do |message| %>
          <li><%= message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>
  
  <div class="field">
    <%= form.label :name %>
    <%= form.text_field :name, size: 40 %>
  </div>
  
  <div class="field">
    <%= form.label :address %>
    <%= form.text_area :address, rows: 3, cols: 40 %>
  </div>
  
  <div class="field">
    <%= form.label :email %>
    <%= form.email_field :email, size: 40 %>
  </div>
  
  <div class="field">
    <%= form.label :pay_type %>
    <%= form.select :pay_type, Order.pay_types.keys,
                    prompt: 'Select a payment method' %>
  </div>
  
  <div class="actions">
    <%= form.submit 'Place Order' %>
  </div>
<% end %>
```

Rails 针对每一种 HTML 表单元素都有对应的 helper 函数。上面的代码中，我们使用了 `text_field`，`email_field` 和 `text_area` helper 函数来获取用户名，用户邮箱和用户地址。在章节 *Generating Forms, on page 389* 中我们将会深入学习表单的 helper 函数。

这里唯一的小技巧是代码链接了一个选择列表。我们用了 `pay_type` 枚举值中定义的 `key` 作为可用的支付方式选项。我们也传递了 `:prompt` 参数，它添加了一个内容是提示文字的虚假选项。

现在再添加一些 CSS 来让表单符合现在的设计风格。同时也要添加一些 Rails 渲染错误状态的样式（一会将会学到）。样式可以添加在 *app/assets/stylesheets/application.scss*：

```scss
// app/assets/stylesheets/application.scss
.depot_form {
	padding: 0 1em;
	h1 {
		font-size: 1.99em;
		line-height: 1.41em;
		margin-bottom: 0.5em;
		padding: 0;
	}
	.field, .actions {
		margin-bottom: 0.5em;
		padding: 0;
	}
	.actions {
		text-align: right;
		padding: 1em 0;
	}
	input, textarea, select, option {
		border: solid thin #888;
		box-sizing: border-box;
		font-size: 1em;
		padding: 0.5em;
		width: 100%;
	}
	label {
		padding: 0.5em 0;
	}
	input[type="submit"] {
		background-color: #bfb;
		border-radius: 0.354em;
		border: solid thin #888;
		color: black;
		font-size: 1.41em;
		font-weight: bold;
		padding: 0.354em 1em;
	}
	input[type="submit"]:hover {
		background-color: #9d9;
	}
	// Also, clean up the error styling
	#error_explanation {
		background-color: white;
		border-radius: 1em;
		border: solid thin red;
		margin-bottom: 0.5em;
		padding: 0.5em;
		width: 100%;
		h2 {
			background: none;
			color: red;
			font-size: 1.41em;
			line-height: 1.41em;
			padding: 1em;
		}
		ul {
			margin-top: 0;
			li {
				color: red;
				font-size: 1em;
			}
		}
	}
	.field_with_errors {
		background: none;
		color: red;
		width: 100%;
		label {
			font-weight: bold;
		}
		label::before {
			content: "! ";
		}
		input,textarea {
			background: pink;
		}
	}
}
```

我们已经准备好表单了。现在添加一些商品进购物车，然后点击 Checkout 按钮。你可能会看到下图样子的页面：

![](images/12/12-2.png)

看起来不错！在我们继续之前，需要在 `new` action 中加入一些验证。我们会改变 `Order` model 来验证用户输入值的合法性。包括支付方式是可选值之一：

```ruby
# app/models/order.rb
class Order < ApplicationRecord
  # ...
  validates :name, :address, :email, presence: true
  validates :pay_type, inclusion: pay_types.keys
end
```

一些人可能会疑惑为什么我们要费劲验证支付方式，它的值不就是给定的选择列表中包含的合法值么？这是因为，一个应用不能假定收到的值仍然包含在出示给定的值中。很有可能会出现一些恶毒的黑客绕过表单直接提交数据。如果他们设置一个未知的支付类型，那他们就能免费获取那些商品了。

注意我们已经在页面顶端循环展示了 `@order.errors`。这些错误也会报告验证失败的信息。

当我们修改验证规则后，我们需要修改 fixture 数据：

```yaml
# test/fixtures/orders.yml
# Read about fixtures at
# https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  name: Dave Thomas
  address: MyText
  email: dave@example.org
  pay_type: Check
two:
  name: MyString
  address: MyText
  email: MyString
  pay_type: 1
```

更进一步，对于一个刚被创建的订单，必须要 line item 在购物车中，因此我们也需要修改 line items 的测试 fixture：

```yaml
# test/fixtures/line_items.yml
# Read about fixtures at
# https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  product: two
  cart: one
two:
  product: ruby
  order: one
```

注意如果你没有做课后练习，那你这次就需要修改 products 和 carts 中的所有引用。

你还可以自行添加其他变动，但是现在的首要目标是让功能性测试通过。这样我们就需要来实现 model。
