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

那么这些变量做了什么声明？最基本的，

## 我们刚刚做了什么

这个迭代非常繁忙，我们已经进行很多天的开发。我们为商店添加了一个购物车，探索一些 Rails 的特性。

- 我们在一次请求中创建一个 Cart 对象，并在接下来的一系列请求中，通过 session 对象定位到同一个 Cart 对象。
- 我们在 concern 中添加一个私有方法，并使它在所有的 controller 中都可以访问。
- 我们创建 carts 和 line items 关联关系，line items 和 products 的关联关系，并且可以通过关联关系相互调用。
- 我们创建一个按钮，可以将商品记录在 cart 中，同时创建一条新的 line item 记录。

## 自习天地

下面是一些你可以自己做的工作：

- 向 session 添加一个变量，用于记录用户访问 store controller 中的 index action 的次数。注意这个页面第一次被访问的情况，此时你的统计尚未保存在 session 中。你可以尝试像这样写：

```ruby
if session[:counter].nil?
```

如果 session 中不存在指定变量，你需要将变量初始化，然后就可以继续使用这个变量进行统计。

- 把上一题中保存的 counter 传递给模版，并在菜单的顶部展示它。提示：`pluralize`方法可能对格式化统计信息有用
- 当用户添加一些东西到购物车时，需要将 counter 重置为 0
- 当 counter 大于 5 时，页面才展示 counter 的数据