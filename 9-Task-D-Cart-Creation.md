现在我们有了一个能展示所有商品的目录，这样可以更好地售卖商品。我们的客户也赞同了目前的工作，因此我们决定接着实现购物车功能。这部分功能将会让我们学会许多新知识，例如 sessions，models 之间的关系，以及在 view 上添加一个新按钮——让我们现在就开始。

## 迭代 D1：找到购物车

我们期望浏览商品的用户会选择商品，然后买下它们。这意味着每一件商品都能被选择然后放入一辆虚拟的购物车，并被我们存储下来。从某种意义上说，我们的顾客会选择他们需要的所有商品，接着在购物车内为这些商品买单，然后由我们的网站出账。

这意味着我们的应用需要追踪由顾客添加到购物车中的所有商品。为了实现这一需求，我们要把购物车存储在数据库中，并且在存储中使用唯一性字段 `cart.id` 在 session 中标记。每一次请求进入，我们就可以在 session 中找到对应的标记，接着使用这一标记去数据库中获取购物车。

我们来创建一个购物车数据库：

```shell
depot> bin/rails generate scaffold Cart
  ...
depot> bin/rails db:migrate
== CreateCarts: migrating ==================================================
-- create_table(:carts)
-> 0.0012s
== CreateCarts: migrated (0.0014s) =========================================
```

在 Rails 中 session 看起来像是 controller 中的一个 hash，因此我们可以在 session 中以 ID 为标记存储购物车，标签化后使用 `:cart_id` symbol：

```ruby
# app/controllers/concerns/current_cart.rb
module CurrentCart
  private

  def set_cart
    @cart = Cart.find(session[:cart_id])
  rescue ActiveRecord::RecordNotFound
    @cart = Cart.create
    session[:cart_id] = @cart.id
  end
end
```

`set_cart()` 函数从在 session 对象中寻找对应的 `:cart_id` 开始，然后尝试寻找对应 ID 的购物车。如果对应的购物车记录不存在（通常发生在 ID 为 `nil` 或其他任何原因的不可用情况），该函数将自动创建一条新的 `Cart` 记录然后在 session 中存下刚刚创建购物车的 ID。

注意我们把 `set_cart()` 函数写在了 `CurrentCart` module 中并且把这个 module 放置在 *app/controllers/concerns* 目录下的一个新文件中。这种方式允许我们在 controllers 共享代码（即便共享的代码仅仅是一个小函数！）。

另外，我们把这一函数标记为 `private`，这一标记会阻止 Rails 将这一函数作为一个 controller 的 action 使用。

## 迭代 D2：把商品关联到购物车

使用 sessions 的原因是我们需要在某处保存购物车。我们会在 *Rails Sessions, on page 377* 章节更详细的介绍 sessions，至于现在该去实现我们的购物车了。

先从简单的开始。一个购物车包含一个商品的集合。基于 *Initial guess at application data diagram on page 67* 章节的内容，同时结合我们与客户的简短交流，我们现在可以生成 Rails models 和迁移来创建对应的数据表了：

```shell
depot> bin/rails generate scaffold LineItem product:references cart:belongs_to
...
depot> bin/rails db:migrate
== CreateLineItems: migrating ==============================================
-- create_table(:line_items)
-> 0.0013s
== CreateLineItems: migrated (0.0014s) =====================================
```

现在数据库中有了可以存储 line items 与购物车和商品关联关系的地方。如果你去查看生成的 `LineItem` 类，就可以看到类中定义了如下关系：

```ruby
# app/models/line_item.rb
class LineItem < ApplicationRecord
  belongs_to :product
  belongs_to :cart
end
```

`belongs_to()` 函数定义了一个访问器函数。在上例中是 `cart()` 和 `product()`。更重要的是这个函数声明了 `line_items` 表中的一条数据是 `carts` 表和 `products` 表中对应数据的子数据。购物车和商品数据存在，则它们对应的一条 line item 才有可能存在。声明 `belongs_to` 的首要规则是：如果一个表中存在任意一列，这个列的值是另一个表中的 ID（数据库设计者通常把这一概念称作外键），那么这个表的对应 model 与另一个表的 model 具有 `belongs_to` 的关系。

那么这些变量做了什么声明？最基本的，它们在 model 对象中加入了导航能力。正因为 Rails 在 `LineItem` 中加入的 `belongs_to` 声明，我们现在就能获取到 `LineItem` 对应的 `Product` 并且展示订单标题：

```ruby
li = LineItem.find(...)
puts "This line item is for #{li.product.title}"
```

为了使两个 model 之间相互关联，我们需要在 model 文件中加入一些声明来强调 model 之间的内在联系。

打开 *app/models* 目录下的 *cart.rb* 文件，添加一个 `has_many()` 的函数调用：

```ruby
# app/models/cart.rb
class Cart < ApplicationRecord
  has_many :line_items, dependent: :destroy
end
```

这句调用中 `has_many :line_items` 部分很显而易见：一辆 cart 含有许多潜在的 line items 关系。每一条 line item 数据都有一列是对 cart ID 的引用。`dependent: :destroy` 部分表示已存在的 line items 依赖于已存在的 cart。从数据库中删除一辆 cart 时，Rails 会帮助我们删除掉与这辆 cart 相关的所有 line items。

现在 Card 已经声明了多条 line items，我们可以通过 cart 对象来引用它们（作为一个集合）：

```ruby
cart = Cart.find(...)
puts "This cart has #{cart.line_items.count} line items"
```

现在为了完整性，我们应该在 `Product` model 中加入 `has_many` 指令。毕竟，如果我们有大量的 carts，每一个 product 可能都存在与之对应的许多 line items。因此，我们也使用验证代码来确保删除 products 时，没有相关的 line items：

```ruby
# app/models/product.rb
class Product < ApplicationRecord
  has_many :line_items
  before_destroy :ensure_not_referenced_by_any_line_item

  #...

  private

  # ensure that there are no line items referencing this product
  def ensure_not_referenced_by_any_line_item
    unless line_items.empty?
      errors.add(:base, 'Line Items present')
      throw :abort
    end
  end
end
```

上述代码中声明了一个具有多条 line items 的 product，然后定义了一个名叫 `ensure_not_referenced_by_any_line_item` 钩子函数。钩子函数是在一个对象生命周期中由 Rails 在给定时机自动调用的函数。在本例中，这个函数将会在 Rails 尝试删除一行数据库数据之前调用。如果钩子函数抛出了 `:abort` 这行数据将不会被删除。

注意我们直接访问了 `errors` 对象。这也是 `validates()` 函数存储错误信息的地方。错误可以与任意单一属性相关，我们在这里创建的错误与基类相关。

在继续之前，添加一条测试来保证在购物车中的商品无法被删除：

```ruby
# test/controllers/products_controller_test.rb
test "can't delete product in cart" do
  assert_difference('Product.count', 0) do
    delete product_url(products(:two))
  end

  assert_redirected_to products_url
end

test "should destroy product" do
  assert_difference('Product.count', -1) do
    delete product_url(@product)
  end
  assert_redirected_to products_url
end
```

然后修改一下 fixture 中的数据来保证商品 two 在所有购物车中：

```yml
# test/fixtures/line_items.yml
one:
  product: two
  cart: one
two:
  product: two
  cart: two
```

我们会在后续 *Specifying Relationships in Models, on page 328* 章节中学习关于 model 之间关系的更多知识。

## 迭代 D3：添加一个按钮

既然做完了，是时候为每一个产品添加一个*添加到购物车*按钮。

我们不需要创建一个新的 controller 甚至不需要创建一个新的 action。看看模板生成的 action，发现有 `index()`、`show()`、`new()`、`eidt()`、`create()`、`update()`、`destroy()`。和目的操作匹配的是 `create()`（`new()` 似乎也行，但它用来接收表单数据供 `create` action 使用）。

一旦做出决定，接下来就按照计划进行。我们创建了什么？显然不是 Cart 或者 Product。我们创建的是 LineItem。看看 *app/controllers/line_items_controller.rb* 文件中的 `create()` 方法相关的注释，将会看见（选择 `create()` 方法）使用的 URL 和 HTTP 请求方法（`POST`）。

`create()` 甚至会建议使用合适的 UI 控制。我们之前添加链接使用的是 `link_to`，但它默认使用的是 HTTP `GET` 方法。我们想使用 `POST`，所以我们将添加按钮，这意味着我们要使用 `button_to()` 方法。

我们通过特定的 URL 把按钮和 line item 关联起来，我们再次通过 Rails 简单地向 controller 名字后添加 `_path` 使它变成路由。在本例中，我们使用 `line_items_path`。

尽管如此，还有一个问题是，`line_items_path` 方法如何知晓何种商品将会加入我们的购物车？我们需要根据点击的按钮将 Product 的 ID 传入。所有需要我们做的——在调用 `line_item()` 方法时，将 `:product_id` 选项传入，甚至可以传入 product 实例——Rails 在类似场景下，会自动从实例中提炼 ID。

所有在 *index.html.erb* 文件中处理的，需要添加一行代码，具体如下：

```erb
<#= app/views/store/index.html.erb =>
<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>
<h1>Your Pragmatic Catalog</h1>
<ul class="catalog">
  <% cache @products do %>
    <% @products.each do |product| %>
      <% cache product do %>
        <li>
          <%= image_tag(product.image_url) %>
          <h2><%= product.title %></h2>
          <p>
            <%= sanitize(product.description) %>
          </p>
          <div class="price">
            <%= number_to_currency(product.price) %>
            <%= button_to 'Add to Cart', line_items_path(product_id: product) %>
          </div>
        </li>
      <% end %>
    <% end %>
  <% end %>
</ul>
```

我们也需要处理两个样式问题。`button_to` 创建了 HTML 标签 `<form>`，且 `form` 包含了一个 HTML 标签 `<div>`，两个都是出现在下一行的正常的块级元素。我们想要把它放在价格元素的旁边。我们处理这个的同时，我们想要按钮更大更好看一点——没有什么比显眼的按钮更能吸引用户点击它了。我们在 *store.scss* 文件中处理它们两个。

```scss
// app/assets/stylesheets/store.scss
{
    .price {
      font-size: 1.414em;
    }

    form, div {
      display: inline;
    }

    input[type="submit"] {
      background-color: #282;
      border-radius: 0.354em;
      border: solid thin #141;
      color: white;
      font-size: 1em;
      padding: 0.354em 1em;
    }

    input[type="submit"]:hover {
      background-color: #141;
    }
}
```

现在我们的 index 页面如下图所示。在点击按钮之前，我们需要在 line items controller 中修改 `create` 方法：期望 product ID 作为表单参数。从这开始，我们明白了在模型中 ID 是多么的重要。Rails 通过 ID 识别 model 对象（及相关的数据库中的一条数据）。向 `create` 方法传入 ID，标识出唯一需要添加的 product。

![catalog list](images/9/9-1.png)

为什么是 `create` 方法？一个链接默认的 HTTP 方法是 `GET`；一个按钮对应的是 `POST`。Rails 用约定决定调用哪个方法。参考 *app/controllers/line_items_controller.rb* 文件中的注释查看其他的约定。我们将在 Depot 应用中广泛应用这些约定。

现在让我们修改 LineItemsController 来找到当前 session （如果不存在，新创建一个）的购物车，并向购物车中添加选中的 product，并且展示购物车包含的内容。

我们用在 Iteration D1 中实现的 CurrentCart concern 找到在 session 中的购物车。

```ruby
# app/controllers/line_items_controller.rb
class LineItemsController < ApplicationController
  include CurrentCart
  before_action :set_cart, only: [:create]
  before_action :set_line_item, only: [:show, :edit, :update, :destroy]

  # GET /line_items
  #...
end
```

我们 include CurrentCart 模块，并声明在 `create` 之前的调用的 `set_cart` 方法。我们将在章节 *Callbacks* 深入了解回调。现在只需要了解 Rails 提供了将函数们串起来的能力，它被称作 before、after，甚至是 controller 的 around action。

事实上，正如所看到的，在 `show()`、`edit()`、`update()` 或者 `destroy()` 被调用之前，生成的 controller 已经通过此能力来设置实例变量 `@line_items` 的值。

既然知道了 `@cart` 的值被设置成当前购物车，我们需要做的是修改 *app/controllers/line_items_controller.rb* 文件中 `create()` 方法中少量的代码来构建 `line_item`

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.line_items.build(product: product)
  respond_to do |format|
    if @line_item.save
      format.html { redirect_to @line_item.cart, notice: 'Line item was successfully created.' }
      format.json { render :show, status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

我们使用 `params` 从请求中获取 `:product_id`。`params` 对象在 Rails 中非常重要。它包含了所有来自浏览器的请求参数。我们将其存储在局部变量中，是因为它不需要在 `view` 中使用。

接下来，我们将找到的 `product` 传给 `@cart.line_items.build`。这将会在 `@cart` 和 `product` 之间建立新的 `line item` 关系。你可以在任意一方建立关系，Rails 负责在双方建立联系。

我们在名叫 `@line_item` 实例变量中保存 `line item`。

方法余下的代码负责处理错误，更多错误处理细节见迭代 E2（还有我们本身不需要，但是 Rails 有能力处理的 JSON 请求）。现在我们想修改的只有一件事：一旦 `line_item` 创建，我们需要重定向到购物车页面，而不是回到 `line_item_path`。因为 `line_item` 知道如何找到 `cart` 对象，所有需要我们处理的是添加 `.cart` 来调用。确保代码能按照预期工作之后，我们尝试在页面上添加购物车按钮。

下图将展示我们看到的。

![catalog list](./images/9/9-2.png)

这似乎有点平淡无奇。我们使用模板生成 cart 。但我们只是创建了它，而没有给它提供任何属性，因此页面（view）没有展示内容。到现在为止，让我们写一个简单的模板（我们会花一些时间来让它变的更好看）。像这样创建或替换文件 *views/carts/show.html.erb*

```ruby
<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>
  <h2>Your Pragmatic Cart</h2>
<ul>
  <% @cart.line_items.each do |item| %>
    <li><%= item.product.title %></li>
  <% end %>
</ul>
```

我们还需要提高一下提示信息的视觉效果。当一名用户向购物车中添加一件商品，系统会提示“该商品已被成功加入购物车”。Rails 提示文本的默认样式是绿色的，与我们的应用风格格格不入。我们现在把加粗过的提示文本放到一个绿盒子里。在 *app/assets/stylesheets/application.scss* 中加入下面代码：

```scss
// app/assets/stylesheets/application.scss
.notice, #notice {
  background: #ffb;
  border-radius: 0.5em;
  border: solid 0.177em #882;
  color: #882;
  font-weight: bold;
  margin-bottom: 1em;
  padding: 1em 1.414em;
  text-align: center;
}
```

现在万事俱备了，让我们回到开始再次点击添加到购物车按钮，就可以看到页面效果如下图显示：

![](images/9/9-3.png)

回到首页 [http://localhost:3000/](http://localhost:3000/)，挑选一个不同的商品加入购物车。你会看到在购物车中除了两条原本的商品条目，还加入了我们选择的新商品。看起来我们的购物车正常工作了。

我们修改了 controller 中的函数，因此我们一定要同步更新相应的函数测试。

一开始，我们只需要用 `post` 方法传递一个 product ID。其次，我们必须考虑到不再重定向到 line item 页的事实。我们重定向到了购物车页，其中 cart ID 是保存在 cookie 中的状态数据。因为这是一个整合测试，并不关注代码如何实现，所以我们应该关注用户被重定向后看到的东西：一个存在他们加入的相应商品、以及商品所在的购物车的页面。

我们在 *test/controllers/line_items_controller_test.rb* 更新下面代码：

```ruby
# test/controllers/line_items_controller_test.rb
test "should create line_item" do
  assert_difference('LineItem.count') do
    post line_items_url, params: { product_id: products(:ruby).id }
  end
  follow_redirect!

  assert_select 'h2', 'Your Pragmatic Cart'
  assert_select 'li', 'Programming Ruby 1.9'
end
```

现在来运行测试：

```bash
depot> bin/rails test test/controllers/line_items_controller_test.rb
```

现在可以给我们的客户看看目前的应用了，我们请她过来，自豪地向她展示我们优秀的购物车。她的反应出乎我们的意料，她*啧啧啧*声的回应让我们难以确定她究竟想表达什么意思。

“一辆真实的购物车”，她解释道：“不会将相同的两件商品分隔开展示。相反，它们会合并成一项同时数量变为 2。”看来我们下一个迭代有事做了。

## 我们刚刚做了什么

这个迭代非常繁忙，我们已经进行很多天的开发。我们为商店添加了一个购物车，探索一些 Rails 的特性。

- 我们在一次请求中创建一个 Cart 对象，并在接下来的一系列请求中，通过 session 对象定位到同一个 Cart 对象。
- 我们在 concern 中添加一个私有方法，并使它在所有的 controller 中都可以访问。
- 我们创建 carts 和 line items 关联关系，line items 和 products 的关联关系，并且可以通过关联关系相互调用。
- 我们创建一个按钮，可以将商品记录在 cart 中，同时创建一条新的 line item 记录。

### 自习天地

下面是一些你可以自己做的工作：

- 向 session 添加一个变量，用于记录用户访问 store controller 中的 index action 的次数。注意这个页面第一次被访问的情况，此时你的统计尚未保存在 session 中。你可以尝试像这样写：

```ruby
if session[:counter].nil?
```

如果 session 中不存在指定变量，你需要将变量初始化，然后就可以继续使用这个变量进行统计。

- 把上一题中保存的 counter 传递给模版，并在菜单的顶部展示它。提示：`pluralize` 方法可能对格式化统计信息有用。
- 当用户添加一些东西到购物车时，需要将 counter 重置为 0。
- 当 counter 大于 5 时，页面才展示 counter 的数据。
