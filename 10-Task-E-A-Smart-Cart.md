尽管我们已经实现了基本的购物车功能，但距离完美的购物车这个目标还有些距离。我们以接下来的功能作为达成此目标的新起点，购物车应该能够将加入的相同商品合并。并且当购物车的相关操作出现错误时，这些错误应得到妥善处理，同时将其告知用户和系统管理员。

## 迭代 E1: 创造更智能的购物车

根据需求我们需要统计购物车中相同 line_item 的数量，所以要对 line_items 表修改。于是在功能开发前，我们需要进行迁移的编写，如下：

```shell
bin/rails generate migration add_quantity_to_line_items quantity:integer
```

通过迁移文件的名称 Rails 将获知要向 line_items 表增加字段，命令行结尾的参数分别表示增加字段的字段名称和字段类型。AddXXXToTABLE 和 RemoveXXXFromTABLE 是 Rails 能够识别的迁移文件名称模式，不过名称中的 XXX 将被忽略，被增加或删除的字段名及字段类型在文件名后方书写。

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
  current_item = line_items.find_by(product_id: product.id)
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

```erb
<!-- app/views/carts/show.html.erb -->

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
- 接着计算购物车中每种 line_item 的数量（通过按 `product_id` 分组实现），最后查询的结果是一组 `product_id` 与数量的键值对。 
- 遍历上述查询结果
- 在遍历时，当数量大于 1 时我们将对应购物车中的相应 line_item 删除，并创建一条符合当前数量的 line_item。

Rails 让我们能够使用既简单又优雅的方式实现上述代码。

接着像其他迁移一样应用它：

```shell
bin/rails db:migrate
```

购物车的展示结果如下：

![catalog list](images/10/10-1.png)

现在还不是高兴的时候，因为迁移有个十分重要的概念，它必须能够回滚，所以我们还需要编写 `down()` 方法。`down()` 首先要查看到数量大于 1 的 line_item，然后创建来自相同商品的 line_item 加入对应购物车，并将数量置为 1，最后删除之前查找到的 line_item。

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

Rails 提供了一些 Rake 任务，通过相应的命令可以检查迁移的状态：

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

在我们修改业务逻辑的同时对应的单元测试也需要修改。需要注意的是，用户在页面上看见的是 unicode 字符 `×`，而不是 `&times;` 字符串。如果你无法在自己的操作系统或键盘上敲出对应字符，可以在测试中用 `\u00D7` 替代（unicode 代码需要用双引号包含，这样在 Ruby 中才会被转义）。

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

很高兴我们开发的购物车初具雏形，接着可以向客户展示这一阶段的工作成果。她十分开心，购物网站已经具备了基本的功能。不过她也提出了一些疑问，她阅读了一些电子商务网站披露的文章，讲述了通过浏览器地址中包含的敏感参数会造成安全问题。她注意到访问购物车列表的地址 `carts/nnn` 中的 `nnn` 正是购物车的 ID。当她修改 `nnn` 的值时网站会显示错误的界面。

这让我们显得十分不专业，所以我们下个迭代的目标是使应用更具弹性，能够顺畅处理一般异常情况。

## 迭代 E2: 错误处理

在下面的截图中，明显地可以看见我们的应用在 cart controller 67 行报错了。你的错误行号可能不一样，因为和书相关的源代码文件都被格式化过。如果你去找对应的行，你会找到如下代码：

```ruby
@cart = Cart.find(params[:id])
```

![error](images/10/10-3.png)

如果没有找到 cart，Active Record 会抛出一个需要我们处理的 `RecordNotFound` 错误。问题是怎么出现的呢？

我们在静默它，忽略了它。从安全的角度来说，这可能是最好的办法，因为它没有向潜在的攻击者提供有用的信息。同时，它也意味着，如果我们的代码存在生成错误的 *cart IDs* bug 时，我们的应用会出现不响应外界请求的情况，没有人知道发生了错误。

相反，当错误发生了，我们将采取两个措施。第一个措施，我们通过 Rails 提供的 logger 将日志写入内部的日志文件中去。第二个措施，我们将向我们的站点用户重新展示 *catalog* 页面，并给出简短提示信息（类似无效购物车的信息）, 以便他们能继续使用我们的站点。

Rails 在处理错误和错误报告有非常便利的方式。它定义了一个叫 *flash* 的结构，一个 `Flash` 是一个篮子（类似 `Hash`），可以在执行请求时，将信息存入。*falsh* 在下次请求后其内容会被自动删除。通常，`flash` 用来收集错误信息。举个例子，当我们的 `show` action 探测到传入的 ID 是非法的。它将错误信息存储在 *flash* 中，并重定向到 `index()` action 重新展示商品目录页面。`index` action 的视图能摘录出错误并展示在页面的顶部。 页面通过 `flash` 方法访问 *flash* 中的信息。

为什么不能将错误信息存储在旧的实例变量中呢？记住，在我们的应用向浏览器发送重定向请求之后，浏览器发送一个新的请求到我们的应用。与此同时，我们收到了请求，我们的应用已经发生了变化；所有前一个请求的实例变量都被销毁了，*flash* 数据存储在 session 中，以确保两次请求都可以取到信息。

基于 *flash* 数据的背景，我们创建了一个 `invalid_cart()` 方法来报告此问题。

```ruby
# app/controllers/carts_controller.rb

class CartsController < ApplicationController
  before_action :set_cart, only: [:show, :edit, :update, :destroy]
  rescue_from ActiveRecord::RecordNotFound, with: :invalid_cart

  # GET /carts
  # ...
  private
  # ...
  def invalid_cart
    logger.error "Attempt to access invalid cart #{params[:id]}"
    redirect_to store_index_url, notice: 'Invalid cart'
  end
end
```

`rescue_from` 捕获处理 `Cart.find()` 抛出的异常，在此过程中，我们做了以下工作：

- 使用 Rails logger 记录错误，每一个 controller 都有一个 logger 属性。在这里，我们记录 error 级别的错误日志。
- 使用 `redirect_to` 方法重定向到商品目录页面，`:notice` 参数指定了存储在 *flash* 中的信息作为一个通知。 为什么在这里是重定向而不是展示商品目录页面？如果是重定向，用户浏览器最终会展示 store URL, 而不是 *http://.../cart/wibble*。这种方式暴露更少信息。我们也会阻止用户点击刷新按钮，反复触发错误。

有了这个代码，我们通过输入以下地址，就能重新运行客户有问题的查询。
http://localhost:3000/carts/wibble

我们不会在浏览器里看见一堆错误了，相反，商品目录页面的错误信息展示在如下截图中。

![invalid-cart](images/10/10-4.png)

假如，我们看到了日志文件的尾部，我们看见我们的信息：

```
Started GET "/carts/wibble" for 127.0.0.1 at 2016-01-29 09:37:39 -0500
Processing by CartsController#show as HTML
  Parameters: {"id"=>"wibble"}
  ^[[1m^[[35mCart Load (0.1ms)^[[0m SELECT "carts".* FROM "carts" WHERE
"carts"."id" = ? LIMIT 1 [["id", "wibble"]]
Attempt to access invalid cart wibble
Redirected to http://localhost:3000/
Completed 302 Found in 3ms (ActiveRecord: 0.4ms)
```

在 Unix 机器上，我们可能使用 tail 或者 less 查看日志文件。在 Windows 上，你能用你最喜欢的编辑器，通常来说保持打开一个窗口来展示添加到文件中的新行是个好主意。 在 Unix 上，你可以是用 tail -f, 可以为 Windows 下载安装 tail 命令， 或者下载安装一个图形化的工具。还有一些 OS X 用户使用 Console.app 来跟踪日志文件，只需要在命令行中输入 `open development.log` 即可。

这是互联网，我们不能只担心我们发布的 web 表单； 我们还要担心每一个可能的接口，因为恶意程序能隐藏在我们提供的HTML中，并且尝试提供额外的参数。非法购物车不是我们最大的问题，我们也想阻止访问其他人的购物车。

通常，你的 controller 是你的第一道防线， 让我们继续从允许的参数列表中删除 cart_id：

```ruby
# app/controllers/line_items_controller.rb
def line_item_params
  params.require(:line_item).permit(:product_id)
end
```

通过重新运行 controller tests，我们能看到这一点：

```bash
bin/rails test:controllers
```

没有测试失败，但是检查我们的 *log/test.log* 文件，揭示了挫败安全问题的企图：

```
LineItemsControllerTest: test_should_update_line_item
-----------------------------------------------------
(0.0ms) begin transaction
LineItem Load (0.1ms) SELECT "line_items".* FROM
"line_items" WHERE "line_items"."id" = ? LIMIT 1 [["id", 980190962]]
Processing by LineItemsController#update as HTML
Parameters: {"line_item"=>{"product_id"=>nil}, "id"=>"980190962"}
LineItem Load (0.1ms) SELECT "line_items".* FROM
"line_items" WHERE "line_items"."id" = ? LIMIT 1 [["id", "980190962"]]
Unpermitted parameter: cart_id
(0.0ms) SAVEPOINT active_record_1
(0.1ms) RELEASE SAVEPOINT active_record_1
Redirected to http://test.host/line_items/980190962
Completed 302 Found in 2ms (ActiveRecord: 0.2ms)
(0.0ms) rollback transaction
```

让我们清理一下测试用例，来消灭这个问题

```ruby
# test/controllers/line_items_controller_test.rb
test "should update line_item" do
  patch line_item_url(@line_item), 
  params: { line_item: { product_id: @line_item.product_id } } 
  assert_redirected_to line_item_url(@line_item)
end
```

在这里，我们清空测试日志，重新运行测试

```bash
bin/rails log:clear LOGS=test
bin/rails test:controllers
```

最后扫视一遍日志，没有发现这个问题了。

定期检查日志，非常有用，日志中包含了很多有用的信息。

在迭代的结束，我们打电话把客户请过来，告诉错误已经得到了在妥善的处理。她非常高兴，并继续体验其他功能。她注意到了，我们的新购物车（购物车为空的时候）展示存在一个小问题，没有办法清空购物车。我们将在下个迭代处理这个小改动，并且是在返回主页之前处理。

## 迭代 E3：购物车开发的收尾工作

目前我们已经知道还需要实现置空购物车的功能，接着需要给购物车添加链接，并修改 carts_controller 中 `destroy()` 方法以清空 session 中的购物车信息。

> **David 面面观：路由方法的对比 product_path vs product_url**
> 弄清 `product_url` 和 `product_path` 的使用时机其实并不复杂。
>
> 当你使用 `product_url` 时你将获得含有访问协议和域名的完整路径，比如 `http://example.com/products/1`。一般在使用 `redirect_to` 时会使用 `product_url`，当进行重定向跳转时需要完整的路径（包含 HTTP 协议和域名）。如果你从一个域名跳转到另一个域名时也是同理，如 `product_url(domain: "exapmle2.com", product: product)`。
>
> 除上述情况外，使用 `product_path` 足矣。它只会生成 `/products/1` 的路径，其使用场景可以是链接，也可以是表单，比如 `link_to "My lovely product", product_path(product)`。
>
> 不过由于浏览器的兼容处理，上述两种路由地址有时也可以互换，也就是说即使使用 `redirect_to product_path` 也可能正常运行，但有可能它的协议是无效的。关于链接你也可以修改为 `link_to product_url`，但返回的 HTML 可能会被杂乱的访问路径所干扰，所以这样做并不是一个好主意。

接着在模板中添加 `button_to()` 方法：

```erb
<!-- app/views/carts/show.html.erb -->

<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>

<h2>Your Pragmatic Cart</h2>
<ul>
  <% @cart.line_items.each do |item| %>
    <li><%= item.quantity %> &times; <%= item.product.title %></li>
  <% end %>
</ul>

<%= button_to 'Empty cart', @cart, method: :delete,
    data: { confirm: 'Are you sure?' } %>
```

在 controller 中需要修改 `destroy()` 方法，以保证用户已经删除购物车并在 session 中将购物车信息清空，接着再重定向到商店首页并显示提示信息。

```ruby
# app/controllers/carts_controller.rb

def destroy
  @cart.destroy if @cart.id == session[:cart_id]

  session[:cart_id] = nil
  respond_to do |format|
    format.html { redirect_to store_index_url,
      notice: 'Your cart is currently empty' }
    format.json { head :no_content }
  end
end
```

接着是修改对应的测试：

```ruby
# test/controllers/carts_controller_test.rb

test "should destroy cart" do
  post line_items_url, params: { product_id: products(:ruby).id }
  @cart = Cart.find(session[:cart_id])

  assert_difference('Cart.count', -1) do
    delete cart_url(@cart)
  end
  assert_redirected_to store_index_url
end
```

现在可以在购物车上点击 Empty cart 按钮，接着将回到商店首页，并看见如下截图的展示信息。

![store-index](images/10/10-5.png)

然后再移除添加 line_item 时的 flash 信息：

```ruby
# app/controllers/line_items_controller.rb

def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product)
  respond_to do |format|
    if @line_item.save
      format.html { redirect_to @line_item.cart }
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

最后再装饰一下购物车的展示，因为基于 `<li>` 的布局样式不易修改，所以需要将其修改为更易应用样式美化的 table 布局。

```erb
<!-- app/views/carts/show.html.erb -->
<article>
  <% if notice %>
    <aside id="notice"><%= notice %></aside>
  <% end %>

  <h2>Your Cart</h2>
  <table>
    <% @cart.line_items.each do |line_item| %>
      <tr>
        <td class="quantity"><%= line_item.quantity %></td>
        <td><%= line_item.product.title %></td>
        <td class="price"><%= number_to_currency(line_item.total_price) %></td>
      </tr>
    <% end %>
    <tfoot>
      <tr>
        <th colspan="2">Total:</th>
        <td class="price"><%= number_to_currency(@cart.total_price) %></td>
      </tr>
    </tfoot>
  </table>
  <%= button_to 'Empty cart', @cart,
      method: :delete,
      data: { confirm: 'Are you sure?' } %>
</article>
```

要使用上述代码正常运行还需要补充两个方法，用于计算 line_item 的总价和整个购物车中物品的总价。我们先补充 line_items 中的方法：

```ruby
# app/models/line_item.rb

def total_price
  product.price * quantity
end
```

接着用 `Array::sum()` 实现 `Cart` 中的总价计算：

```ruby
# app/models/cart.rb

def total_price
  line_items.to_a.sum { |item| item.total_price }
end
```

最后购物车展示页面的样式修饰：

```scss
// Place all the styles related to the Carts controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: https://sass-lang.com/
.carts {
  table {
    border-collapse: collapse;
  }
  td {
    padding: 0.5em;
  }
  td.quantity {
    white-space: nowrap;
  }
  td.quantity::after {
    content: " ×";
  }
  td.price {
    font-weight: bold;
    text-align: right;
  }
  tfoot {
  th, th.price {
    font-weight: bold;
    padding-top: 1em;
  }
  th {
    text-align: right;
  }
  th.price {
    border-top: solid thin;
  }
  }
  input[type="submit"] {
    background-color: #881;
    border-radius: 0.354em;
    border: solid thin #441;
    color: white;
    font-size: 1em;
    padding: 0.354em 1em;
  }
  input[type="submit"]:hover {
    background-color: #992;
  }
}
```

展示的页面如下：

![cart-show-page](images/10/10-6.png)

最后再更新对应的单元测试：

```ruby
# test/controllers/line_items_controller_test.rb

test "should create line_item" do
  assert_difference('LineItem.count') do
    post line_items_url, params: { product_id: products(:ruby).id }
  end

  follow_redirect!

  assert_select 'h2', 'Your Cart'
  assert_select 'td', "Programming Ruby 1.9"
end
```

## 我们刚刚做了什么

我们的购物车现在是客户所喜欢的，本迭代我们做了以下工作：
- 向存在的表格中添加一个字段，字段有默认值
- 迁移已有数据到新格式下的表中
- 提供监控到的错误通知
- 使用 logger 记录错误日志
- 从参数白名单移除参数
- 删除数据
- 使用 CSS 美化被渲染的表格

但是，就跟我们想的那样, 沉浸在工作中，我们的客户带着一份杂志周刊，里面有一篇关于 AJAX 风格的浏览器窗口的文章，窗口里内容可以动态更新。Emmm，我们明天来看这个。

### 自习天地

这里有些自己能尝试的东西：
- 新建一个迁移，将产品价格拷贝到 line item，无论何时新建了一条 line item，并改变 Cart 模型中 `add_prodcuct` 方法来捕获价格
- 编写测试用例，包含添加两个不同商品，同一个商品重复添加。断言每一个实例购物车中有多少商品，记住你会修改 fixture 通过 name 来引用 products 和 carts--例如: product: ruby
- 检查其他地方的 products 和 line items 是否有用户友好的错误提示
- 在购物车中增加删除 line items 的能力，这使得每一行都会有一个按钮，并且按钮需要链接到 *LineItemsController* 中的 `destroy` 方法
- 我们在 *LineItemsController* 中组件访问其他用户的购物车，但你仍然可以通过类似于 *http://localhosthost/carts/3* URL 直接访问，看看你能否阻止访问 session 中自己购车之外的任何购物车

