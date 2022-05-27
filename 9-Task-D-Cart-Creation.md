现在我们有了一个能展示所有商品的目录，这样可以更好地售卖商品。我们的客户也赞同了目前的工作，因此我们决定接着实现购物车功能。这部分功能将会让我们学会许多新知识，例如 sessions，models 之间的关系，以及在 view 上添加一个新按钮——让我们现在就开始。

## 迭代 D1：找到购物车

我们期望使用我们网站浏览商品的用户会选择商品然后买下它们。这意味着每一件商品都能被选择然后放入一辆虚拟的购物车，被我们存储下来。从某种意义上说，我们的顾客会选择他们需要的所有商品，接着在购物车内为这些商品买单，然后由我们的网站出账。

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

现在数据库中有了可以存储 line items、购物车和商品的引用的地方。如果你去查看生成的 `LineItem` 类，你可以看到类中定义了如下关系：

```ruby
# app/models/line_item.rb
class LineItem < ApplicationRecord
  belongs_to :product
  belongs_to :cart
end
```

`belongs_to()` 函数定义了一个访问器函数。在上例中是 `cart()` 和 `product()`。更重要的是这个函数告知了 Rails `line_items` 表中的行数据是 `carts` 表和 `products` 表中的行数据的子数据。购物车和商品数据存在，则它们对应的一条 line item 才有可能存在。声明 `belongs_to` 的首要规则是：如果一个表中存在任意一列，这个列的值是另一个表中的 ID（数据库设计者通常把这一概念称作外键），那么这个表的对应 model 与另一个表的 model 具有 `belongs_to` 的关系。

那么这些变量做了什么声明？最基本的，它们在 model 对象中加入了导航能力。正因为 Rails 在 `LineItem` 中加入的 `belongs_to` 声明，我们现在就能获取到 `LineItem` 对应的 `Product` 并且展示订单标题：

```ruby
li = LineItem.find(...)
puts "This line item is for #{li.product.title}"
```

为了能打通两个 model 之间关系的路径，我们需要在 model 文件中加入一些声明来强调 model 之间的内在联系。

打开 *app/models* 目录下的 *cart.rb* 文件，添加一个 `has_many()` 的函数调用：

```ruby
# app/models/cart.rb
class Cart < ApplicationRecord
  has_many :line_items, dependent: :destroy
end
```

这句调用中 `has_many :line_items` 部分很显而易见：一辆 cart 含有许多潜在的 line items 关系。每一条 line item 数据都由一列是对 cart ID 的引用。`dependent: :destroy` 部分表示已存在的 line items 依赖于已存在的 cart。从数据库中删除一辆 cart 时，Rails 会帮助我们删除掉与这辆 cart 相关的所有 line items。

现在 Card 已经声明了多条 line items，我们可以通过 cart 对象来引用它们（作为一个集合）：

```ruby
cart = Cart.find(...)
puts "This cart has #{cart.line_items.count} line items"
```

现在为了完整性，我们应该在 `Product` model 中加入 `has_many` 指令。毕竟，如果我们有大量的 carts，每一个 product 可能都存在与之对应的许多 line items。因此，我们也使用验证代码来保护被删除的 products 相关的 line items：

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

我们会在后续章节中学习关于 model 之间关系的更多知识，在章节 *Specifying Relationships in Models, on page 328*。
