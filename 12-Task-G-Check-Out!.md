## 迭代 G：结账

盘点一下，到目前为止，我们做了一个基本的产品管理系统；我们已经实现了产品目录，拥有一个看起来很时髦的购物车。基于此，现在我们需要买主真正购买购物车中的商品。让我们实现一个结账功能。

我们不会在此过多纠缠。现在，所有需要我们做的事情是捕捉客户的联系方式和付款详情。有了这些，我们就可以在数据库中构建一个订单。在此过程中，我们将进一步研究模型、验证和表单处理。
## 迭代 G1：捕获一个订单

一个订单由多个 `line_ items` 以及交易细节。我们的购物车已经包含了 `line_items` 。所以，我们需要做的是基于67页和客户简短交流的应用数据图表最初设想，向 `line_items` 中增加一列 `order_id` 以及创建 `order` 表。

首先，我们创建 `order` model，并更新 `line_items` 表。
```bash
depot> bin/rails generate scaffold Order name address:text email pay_type:integer
depot> bin/rails generate migration add_order_to_line_item order:references
```

注意，我们有两个字段没有指定数据类型，这是因为数据类型默认为 string 类型。还有另一种捷径，Rails 在常见场景中让事情变得简单，而不是在你声明数据类型的时候让事情变得笨重。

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

Joe Ask: 信用卡在哪执行？
在真实世界中，我们可能想让我们应用能够处理商业结账。我们甚至想集成处理信用卡。可是集成后端支付处理系统需要大量的耗费心思的文书工作，这会分散读者对 Rails 的注意力，所以我们现在暂不讨论这些细节。

因为数据库中 schema_migrations 表中没有最新的两个迁移记录。 `db:migrate` 任务执行两个迁移到数据库中。我们当然可以创建好一个迁移之后，就执行一次迁移任务。

