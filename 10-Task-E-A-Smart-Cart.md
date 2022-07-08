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
