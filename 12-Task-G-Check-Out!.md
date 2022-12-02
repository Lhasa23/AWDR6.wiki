盘点一下，到目前为止，我们做了一个基本的产品管理系统；我们已经实现了产品目录，拥有一个看起来很时髦的购物车。基于此，现在我们需要买主真正购买购物车中的商品。让我们实现一个结账功能。

我们不会在此过多纠缠。现在，所有需要我们做的事情是获取客户的联系方式和付款详情。有了这些，我们就可以在数据库中构建一个订单。在此过程中，我们将进一步研究模型、验证和表单处理。

## 迭代 G1：捕获一个订单

一个订单由多个 `line_ items` 以及交易细节组成。我们的购物车已经包含了 `line_items` 。所以，我们需要做的是基于 67 页和客户简短交流的应用数据图表最初设想，向 `line_items` 中增加一列 `order_id` 以及创建 `order` 表。

首先，我们创建 `order` model，并更新 `line_items` 表。

```bash
depot> bin/rails generate scaffold Order name address:text email pay_type:integer
depot> bin/rails generate migration add_order_to_line_item order:references
```

注意，我们有两个字段没有指定数据类型，这是因为数据类型默认为 string 类型。这是另一种快捷方式，Rails 在常见场景中让事情变得简单，而不是在你声明数据类型的时候让事情变得笨重。

注意，我们把 `pay_type` 定义成整型，这是一种高效的数据存储方式，它只能存储离散值；用这种方式存储数据要求记录值和支付方式的关系。Rails 通过在 model 类中定义枚举来实现。将以下代码添加到 **app/model/order.rb** 文件中：

```ruby
# depot/app/models/order.rb
class Order < ApplicationRecord
  enum pay_type: {
    "Check" => 0,
    "Credit card" => 1,
    "Purchase order" => 2
  }
end
```

最后，我们需要更新第二个迁移，来设置 cart_id 可以是 null。通过更新现有的 `add_reference` 那一行，添加 `null: true`，然后新增一行 `change_column` 让 cart_id 字段可以为 null。

```ruby
# rails6/depot_o/db/migrate/20190425000008_add_order_to_line_item.rb
class AddOrderToLineItem < ActiveRecord::Migration[6.0]
  def change
    add_reference :line_items, :order, null: true, foreign_key: true
    change_column :line_items, :cart_id, :integer, null: true
  end
end
```

既然我们创建好了迁移，我们执行一下：

```bash
depot> bin/rails db:migrate
== 20190425000007 CreateOrders: migrating ==============================
-- create_table(:orders)
-> 0.0022s
== 20190425000007 CreateOrders: migrated (0.0022s) =====================
== 20190425000008 AddOrderToLineItem: migrating ========================
-- add_column(:line_items, :order, :reference)
-> 0.0025s
-- change_column(:line_items, :cart_id, :integer, {:null=>true})
-> 0.0220s
== 20190425000008 AddOrderToLineItem: migrated (0.0246s) ===============
```

> Joe Ask: 信用卡在哪执行？
>
> 在真实世界中，我们可能想让我们应用能够处理商业结账。我们甚至想集成处理信用卡。可是集成后端支付处理系统需要大量的耗费心思的文书工作，这会分散读者对 Rails 的注意力，所以我们现在暂不讨论这些细节。

因为数据库中 `schema_migrations` 表中没有最新的两个迁移记录。 `db:migrate` 任务执行两个迁移到数据库中。我们当然可以创建好一个迁移之后，就执行一次迁移任务。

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

一些人可能会疑惑为什么我们要费劲验证支付方式，它的值不就是给定的选择列表中包含的合法值么？这是因为，一个应用不能假定收到的值仍然是某个初始给定的值。很有可能会出现一些恶毒的黑客绕过表单直接提交数据。如果他们设置一个未知的支付类型，那他们就能免费获取那些商品了。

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

### 捕获订单细节

让我们在控制器中实现 `create()` action， 它做了以下处理：
1. 捕获表单中的值，填充 order model object
2. 向订单中添加购物车中 line_items
3. 验证和保存订单，如果失败了，展示恰当的信息，提示用户修正问题
4. 一旦订单保存成功了，删除购物车，重新展示 catalog 页面，展示一个提示信息，表明订单已经生成了。

我们定义他们之间的关系，先定义 line item 对 order 的关系：

```ruby
# app/models/line_item.rb
class LineItem < ApplicationRecord
   belongs_to :order, optional: true
   belongs_to :product
   belongs_to :cart, optional: true

   def total_price
    product.price * quantity
   end
end
```

然后，定义 order 对 line item 的关系，再次表明所有的 line item 属于 order，一旦 order 删除了，删除所有的相关的 line items。

```ruby
# app/models/order.rb
class Order < ApplicationRecord
  has_many :line_items, dependent: :destroy
  # ...
end
```

最终 `create()` action 的代码实现类似这样：

```ruby
# app/controllers/orders_controller.rb
def create
  @order = Order.new(order_params)
  @order.add_line_items_from_cart(@cart)
  respond_to do |format|
    if @order.save
      Cart.destroy(session[:cart_id])
      session[:cart_id] = nil
      format.html { redirect_to store_index_url, notice: 'Thank you for your order.' }
      format.json { render :show, status: :created, location: @order }
    else
      format.html { render :new }
      format.json { render json: @order.errors, status: :unprocessable_entity }
    end
  end
end
```

我们首先创了一个新的 Order 对象，然后使用表单中的数据初填充它。然后，添加 cart 中的 line items 到这个 order 对象中；我们稍后会写一个方法 `add_line_items_from_cart` 来处理它。

接下来，将 order 及其子项和 line_items 保存到数据库中。在次过程中，order 对象会执行数据验证（但我们会理解得到结果）。

> Joe Asks: 我们会创建重复的订单吗?
>
> Joe 对我们的控制器中两个 action: `new` 和 `create` 都创建了 Order 对象表示担忧。他很奇怪，为什么这不会导致数据库中出现重复订单。
>
> 答案是： `new` 仅仅在内存中创建了 Order 对象，以便为代码模板提供一些可供使用的东西。一旦响应发送给浏览器了，这个对象就会被抛弃，最终被 ruby 的垃圾收集器回收。它永远不会保存到数据库中。
>
> `create` 也会创建 Order 对象，而且会被表单的数据填充，这个对象确实保存到了数据库中。因此，model 对象有两个角色：映射数据到数据库或者反过来，同时，它也作为保存业务数据的常规对象。它只在需要保存的时候才会影响（写进）数据库，通常是调用 `save(）` 方法。

保存成功了，我们要做两件事。首先，删除 session 中的购物车，为客户下一次订单做准备。然后，重新展示 catalog 页面，使用 `redirect_to` 方法展示一个成功的消息。相反，如果保存失败了，重新展示购物车和结账表单。

在 `create` action 中，我们假设 order 对象已经有了 `add_line_items_from_cart()` 方法，我们现在来实现它：

```ruby
# app/models/order.rb
class Order < ApplicationRecord
# ...
  def add_line_items_from_cart(cart)
    cart.line_items.each do |item|
      item.cart_id = nil
      line_items << item
    end
  end
end
```

对于购物车中每一个 line item，我们将其从购物车转换到 order 里，我们需要做两件事，首先是将 `cart_id` 设置成 `nil`，避免我们删除 cart 的时候出问题。

然后，我们将 item 本身赋值给订单 order 的 line_items 集合中。注意，我们没有对外键做任何特殊处理， 诸如将 `order_id` 列设置为新建的订单。Rails 自动为我们处理了，通过在 model Order 和 LineItem 中的 `has_many()` 和 `belongs_to()`。追加每一个新的 item 到 line_items 集合中，将处理交给 Rails。我们也需要更新测试反应新的重定向。

```ruby
# app/test/controllers/orders_controller_test.rb
test "should create order" do
  assert_difference('Order.count') do
    post orders_url, params: { order: { address: @order.address,
    email: @order.email, name: @order.name,
    pay_type: @order.pay_type } }
  end
  assert_redirected_to store_index_url
end
```

这是本模块的第一个测试，在结账页面，不填写表单并点击 **Place Order** 按钮，你应该看到付款页面展示错误信息，提示字段不能为空，截图如下(12-3):

![](images/12/12-3.png)

假如我们填好了数据（截图如下：12-4），并且点击 **Place Order** 按钮，我们会看到页面回到了 catalog 页面，截图见12-5。

![](images/12/12-4.png)

![](images/12/12-5.png)

但它能正常工作吗？我们在数据库里查看一下，使用 Rails 的命令 `dbconsole`，它将打开一个我们配置的数据库的可交互的命令行界面。
```bash
depot> bin/rails dbconsole
SQLite version 3.8.2
Enter ".help" for instructions
sqlite> .mode line
sqlite> select * from orders;
id = 1
name = Dave Thomas
address = 123 Main St
email = customer@example.com
pay_type = 0
created_at = 2016-05-29 02:31:04.964785
updated_at = 2016-05-29 02:31:04.964785
sqlite> select * from line_items;
id = 10
product_id = 2
cart_id =
created_at = 2016-05-29 02:30:26.188914
updated_at = 2016-05-29 02:31:04.966057
quantity = 1
price = 45
order_id = 1
sqlite> .quit
```

尽管你看到的界面细节上有些不一样，像版本号不一样，日期不一样（价格将展示你之前做的联系中设置的价格），你应该看到一个订单和你选中的一条或者多条 line_item。

现在用户可以付款和购买商品了，客户需要一种方式来查看订单，直接在数据库里查看是不可能被接受的。我们也没有足够的时间来建立一个成熟的后台管理。所以我们将利用现有的各种 **Atom feed readers**（类似RSS订阅），然后把我们的订单数据导出来作为一个 **Atom feed**，从而消费客能够迅速查看他们购买了什么。

## 迭代 G2：Atom Feeds

通过使用一种标准的 feed 格式例如 Atom，你就能立刻为大量提前准备好的客户端带来快捷的服务。 因为 Rails 已经知晓了它们的 ID，日期以及链接。这就能帮助你从这些繁琐的细节中解放出来从而去关注如何制作一个人类可读的订单汇总信息。我们从为 products controller 添加一个新的 action 开始：

```ruby
# app/controllers/products_controller.rb
# ......
def who_bought
  @product = Product.find(params[:id])
  @latest_order = @product.orders.order(:updated_at).last
  if stale?(@latest_order)
    respond_to do |format|
      format.atom
    end
  end
end
# ......
```

> 快问快答：为什么用 Atom？
>
> 有一大堆不同的 feed 格式——而最常提到的无非是 RSS 1.0，RSS 2.0 和 Atom，它们分别于 2000，2002，2005 年提出。这三种格式标准一直被广泛使用。为了适应性考虑，大多数网站都支持多种格式标准兼容，这种兼容其实没有必要，因为反而会增加用户的使用难度，所以通常情况下不推荐这么做。
>
> Ruby 语言提供了一个底层库用来生成任何一种格式（甚至包括其他版本的 RSS）。最佳实践是，稳定使用这三种格式标准之一。
>
> Rails 框架提倡约定大于配置，它选用了 Atom 作为约定的 feed 格式。它被 IETF 指定为互联网社区的一个互联网标准轨道协议。Rails 提供了一个高层级的 helper `atom_feed`，它会处理 Rails 约定中的大量细节例如 ID 和日期。

除了可以获取产品，我们还能检查请求是否过期。还记得在 *迭代 C5：缓存部分结果* 中，当时我们缓存了返回的部分结果，是因为目录展示区是一个高交互区。那么，feeds 和这个差不多，但是使用模板不同。与大量客户端请求同一个页面不同的是，少量客户端重复请求同一个页面。

你可能对浏览器缓存的概念很熟悉；同样的理念也用在 feed 聚合器上。

它工作的方式是返回值包含一些元数据，用于识别内容的最后一次修改以及一个名叫 ETag 的哈希值。如果后续的请求提供了返回数据，服务器就会响应一个空响应体以及一个数据未修改的标识。

由于 Rails 的约定，我们不需要担心中间的机制。你只需要确定好内容的来源，Rails 就会做好剩下的工作。在这里，我们使用最后一条订单。在 `if` 代码中，我们正常的进行一个请求。

然后加入 `format.atom`，我们就能让 Rails 去寻找一个名叫 *who_bought.atom.builder* 的模板。这个模板可以使用通用 XML 功能，Builder 会提供和使用 Atom feed 格式对应的 `atom_feed` helper 方法：

```ruby
# app/views/products/who_bought.atom.builder
atom_feed do |feed|
  feed.title "Who bought #{@product.title}"

  feed.updated @latest_order.try(:updated_at)

  @product.orders.each do |order|
    feed.entry(order) do |entry|
      entry.title "Order #{order.id}"
      entry.summary type: 'xhtml' do |xhtml|
        xhtml.p "Shipped to #{order.address}"

        xhtml.table do
          xhtml.tr do
            xhtml.th 'Product'
            xhtml.th 'Quantity'
            xhtml.th 'Total Price'
          end
          order.line_items.each do |item|
            xhtml.tr do
              xhtml.td item.product.title
              xhtml.td item.quantity
              xhtml.td number_to_currency item.total_price
            end
          end
          xhtml.tr do
            xhtml.th 'total', colspan: 2
            xhtml.th number_to_currency \
              order.line_items.map(&:total_price).sum
          end
        end
        xhtml.p "Paid by #{order.pay_type}"
      end
      entry.author do |author|
        author.name order.name
        author.email order.email
      end
    end
  end
end
```

在整个 feed 的流程中，我们只需要提供两个信息：最后一次更新的商品名和日期。如果不存在订单，`updated_at` 的值就会为空，Rails 就会使用现在的时间。

然后我们迭代每一个通过 `@product.orders` 关联到产品的订单。不过商品和订单并没有直接关系，它们通过 line items 间接关联。一个商品的订单就是这个商品对应的 line items 的订单。我们可以通过定义一个 `orders()` 函数来实现这一关系，但是 Rails 提供了一种方法来帮助我们实现，因为这个间接关系也是一种常用的模式。我们之前使用 `has_many()` 函数是为了定义商品关联多条 line items，不过这一函数也有一个可选的参数 `through`：这个参数会告知 Rails 这个是间接关系。在本例中，我们告知了 Rails 一个商品会通过存在的 line items 关联多条订单：

```ruby
# app/models/product.rb
class Product < ApplicationRecord
  has_many :line_items
  has_many :orders, through: :line_items
  #...
end
```

对于每一个订单，我们提供了 `title`、 `summary` 和 `author`。 `summary` 是完整的 XHTML， 我们通过它生成了表格，表格包含产品名称、订单数量以及总价。我们在表格的后面加上一个包含 `pay_type` 的段落。

为了能让它生效，我们需要定义一个路由。对应的 action 响应 HTTP GET 请求，并且会对集合成员（准确的说，是单个的商品）进行操作，而不是整个集合（在本例中指的是全部产品）：

```ruby
# depot/config/routes.rb
Rails.application.routes.draw do
   resources :orders
   resources :line_items
   resources :carts
   root 'store#index', as: 'store_index'
   resources :products do
    get :who_bought, on: :member
  end
  # For details on the DSL available within this file, see
  # https://guides.rubyonrails.org/routing.html
end
```

我们可以自己动手尝试一下：

```bash
depot> curl --silent http://localhost:3000/products/3/who_bought.atom
<?xml version="1.0" encoding="UTF-8"?>
<feed xml:lang="en-US" xmlns="http://www.w3.org/2005/Atom">
  <id>tag:localhost,2005:/products/3/who_bought</id>
  <link type="text/html" href="http://localhost:3000" rel="alternate"/>
  <link type="application/atom+xml" href="http://localhost:3000/info/who_bought/3.atom" rel="self"/>
  <title>Who bought Programming Ruby 1.9</title>
  <updated>2016-01-29T02:31:04Z</updated>
  <entry>
    <id>tag:localhost,2005:Order/1</id>
    <published>2016-01-29T02:31:04Z</published>
    <updated>2016-01-29T02:31:04Z</updated>
    <link rel="alternate" type="text/html" href="http://localhost:3000/orders/1"/>
    <title>Order 1</title>
    <summary type="xhtml">
      <div xmlns="http://www.w3.org/1999/xhtml">
        <p>Shipped to 123 Main St</p>
        <table>
        ...
        </table>
        <p>Paid by check</p>
      </div>
    </summary>
    <author>
      <name>Dave Thomas</name>
      <email>customer@pragprog.com</email>
    </author>
  </entry>
</feed>
```

看起来是正常工作的。现在我们在自己喜欢的 feed reader 中订阅它。

最好我们的客户也能喜欢它。我们已经实现了产品维护、基础的 catalog 页面以及购物车，现在我们也有了一个简单的订单系统。显然我们得写某种完整的应用，但是这可能需要等待新的迭代（在本书我们将跳过它；它没有太多关于 Rails 的新东西）。

### 我们刚刚做了什么

在相当短的时间内，我们做了如下的工作：
- 我们创建了一个表单捕获订单细节，并把它关联到一个新的 order model
- 我们增加了校验，并使用 helper 方法向用户展示错误提示
- 我们提供了一个 feed，从而管理员能够监控进来的订单

### 自习天地

这有些你可以自己尝试的内容：
- 找到 `who_bought` 请求，然后将 HTML 或者 JSON 改成需要尝试的内容。尝试一下通过 ` @product.to_json(include: :orders)` 来渲染包含订单信息的的 JSON 视图。对于 XML，使用 `ActiveModel::Serializers::Xml`
- 当 checkout 已经展示，假如你点击侧边栏中的 **Checkout** 按钮，将会发生什么？在这种情况下，你能找到一种方式禁用按钮吗？
- 可能得付款方式现在是作为常量存储在了 `Order` 类中，你能改一下，把它存到数据库的表中吗？改了之后仍然需要对这个字段做校验吗？
