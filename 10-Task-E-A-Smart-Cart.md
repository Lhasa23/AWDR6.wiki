尽管我们已经实现了基本的购物车功能，但距离完美的购物车这个目标还有些距离。我们以接下来的功能作为达成此目标的新起点，购物车应该能够将加入的相同商品合并。并且当购物车的相关操作出现错误时，这些错误应得到妥善处理，同时将其告知用户和系统管理员。

## 迭代 E1: 创造更智能的购物车

根据需求我们需要统计购物车中相同 line_item 的数量，所以要对 line_items 表修改。于是在功能开发前，我们需要进行迁移的编写，如下：

```shell
bin/rails generate migration add_quantity_to_line_items quantity:integer
```

通过迁移文件的名称 Rails 将获知将向 line_items 表增加字段，命令行结尾的参数分别表示增加字段的字段名称和字段类型。AddXXXToTABLE 和 RemoveXXXFromTABLE 是 Rails 能够识别的迁移文件名称模式，不过名称中的 XXX 将被忽略，被增加或删除的字段名及字段类型在文件名后方书写。

唯有一个关键信息无法通过命令行告知 Rails，这便是字段的默认值。通常情况下字段值默认都是 `null`，但这个需求中被添加至购物车的 line_item 数量至少是 1，所以在应用迁移前要编辑一番迁移文件：

```ruby
# db/migrate/20190425000004_add_quantity_to_line_item.rb
class AddQuantityToLineItems < ActiveRecord::Migration[6.0]
  def change
    add_column :line_items, :quantity, :integer, default: 1
  end
end
```

修改完字段默认值后再应用迁移：

```shell
bin/rails db:migrate
```

现在需要在 `Cart` 中编写一个更加智能的 `add_product()` 方法，这个方法会检测在购物车中是否加入了相同的商品，如果存在相同的商品就增加对应 `LineItem` 的数量，如果不存在相同的商品就创建一个新的 `LineItem`。

```ruby
# app/models/cart.rb
def add_product(product)
  current_item = line_item.find_by(product_id: product.id)
  if current_item
    current_item.quantity += 1
  else
    current_item = line_item.build(product_id: product.id)
  end
  current_item
end
```

`find_by()` 是 `where()` 方法的精简版，但它的返回结果不是数组，而是一个已经存在的 `LineItem` 或 `nil`。

接下来用新编写的 `add_product()` 方法改造 `line_items_controller`。

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to @line_item.cart,
      notice: 'Line item was successfully created.' }
      format.json { render :show,
      status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors,
      status: :unprocessable_entity }
    end
  end
end
```

接着在展示页面中进行一些简单的修改，以展示刚新增的信息。

```ruby
# app/views/carts/show.html.erb

<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>
<h2>Your Pragmatic Cart</h2>
<ul>
  <% @cart.line_items.each do |item| %>
    <li><%= item.quantity %> &times; <%= item.product.title %></li>➤
  <% end %>
</ul>
```

至此，所有的代码已经编写完成，接下来回到商店主页并添加一份已经存在于购物车中的商品，然后我们便会看见购物车中刚才添加的商品显示了数量 2，这表示我们已经完成了合并购物车商品的需求。接下来是迁移数据，需要编写下列迁移文件：

```shell
bin/rails generate migration combine_items_in_cart
```

这次 Rails 无法从生成迁移文件的命令中理解我们的目的，所以不能使用 `change()` 方法，而应该使用 `up()` 和 `down()` 方法替换它。接下来先编写 `up()` 方法：

```ruby
# db/migrate/20190425000005_combine_items_in_cart.rb

def up
  # replace multiple items for a single product in a cart with a
  # single item
  Cart.all.each do |cart|
    # count the number of each product in the cart
    sums = cart.line_items.group(:product_id).sum(:quantity)
    sums.each do |product_id, quantity|
      if quantity > 1
      # remove individual items
      cart.line_items.where(product_id: product_id).delete_all
      # replace with a single item
      item = cart.line_items.build(product_id: product_id)
      item.quantity = quantity
      item.save!
      end
    end
  end
end
```

这段代码涉及大量知识，让我们逐步解析：

- 首先遍历所有购物车
- 接着计算购物车中每种 line_item 的数量（通过按 `product_id` 实现），最后查询的结果是一组 `product_id` 与数量的键值对。
- 遍历上述查询结果
- 在遍历时，当数量大于 1 时我们将对应购物车中的相应 line_item 删除，并创建一条符合当前数量的 line_item。

Rails 让我们能够使用既简单又优雅的方式实现上述代码。

接着像其他迁移一样应用它：

```shell
bin/rails db:migrate
```

购物车的展示结果如下：

![catalog list](images/10/10-1.png)

现在还不是高兴的时候，因为迁移有个十分重要的概念，它必须能够回滚，所以我们还需要编写 `donw()` 方法。`down()` 首先要查看到数量大于 1 的 line_item，然后创建来自相同商品的 line_item 加入对应购物车，并将数量置为 1，最后删除之前查找到的 line_item。

```ruby
# db/migrate/20190425000005_combine_items_in_cart.rb

def down
  # split items with quantity>1 into multiple items
  LineItem.where("quantity>1").each do |line_item|
    # add individual items
    line_item.quantity.times do
      LineItem.create(
        cart_id: line_item.cart_id,
        product_id: line_item.product_id,
        quantity: 1
      )
    end
    # remove original item
    line_item.destroy
  end
end
```

现在我们便可以通过一条命令回滚迁移操作：

```shell
bin/rails db:rollback
```

Rails 提供了一些 Rake 任务，其中有任务可以检查迁移的状态：

```shell
bin/rails db:migrate:status

database: /home/rubys/work/depot/db/development.sqlite3
Status Migration ID Migration Name
--------------------------------------------------
up 20160407000001 Create products
up 20160407000002 Create carts
up 20160407000003 Create line items
up 20160407000004 Add quantity to line items
down 20160407000005 Combine items in cart
```

现在我们可以修改迁移文件并再次应用它，或者将其删除也无不可。如果要检验回滚后的结果，必须先前迁移文件移出，否则 Rails 会认为还有迁移尚未应用。如果你移出了迁移文件便能够看见下述页面：

![cart-list](images/10/10-2.png)

一旦我们将迁移文件移动回来并再次应用它，购物车相同的 line_item 又将合并并显示相应的数量。

在我们修改业务逻辑的同时对应的单元测试也需要修改。需要注意的是，用户在页面上看见的是 unicode 字符 `×`，而不是 `&times;` 字符串。如果你无法在自己的操作系统或键盘上敲出对应字符，可以在测试在用 `\u00D7` 替代（unicode 代码需要用双引号包含，这样在 Ruby 中才会被转义）。

```ruby
# test/controllers/line_items_controller_test.rb
test "should create line_item" do
  assert_difference('LineItem.count') do
  post line_items_url, params: { product_id: products(:ruby).id }
  end
  follow_redirect!
  assert_select 'h2', 'Your Pragmatic Cart'
  assert_select 'li', "1 \u00D7 Programming Ruby 1.9"
end
```

很高兴我们开发的购物车初具雏形，接着可以向客户展示这一阶段的工作成果。她十分开心，购物网站已经具备了基本的功能。不过她也提出了一些疑问，她阅读了一些电子商务网站披露的文章，讲述了通过浏览器地址中包含的敏感参数会造成安全问题。她注意到访问购物车列表的地址 `carts/nnn` 中的 `nnn` 正是购物车的 ID。当她恶意修改 `nnn` 的值时网站会显示错误的界面。

这让我们显得十分不专业，所以我们下个迭代的目标是使应用更具弹性，能够顺畅处理一般异常情况。
