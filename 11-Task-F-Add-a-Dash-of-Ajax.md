## 迭代 F ：添加 Ajax 请求

我们的客户希望我们添加 Ajax 来支持 store。但是 Ajax 是什么呢？

回到过去（大概2005年之前），浏览器被当成了傻瓜式的设备。当你做一个基于浏览器的应用，你会发送素材给浏览器，然后就关闭了会话，与此同时，用户填写表单字段或者点击超链接，你的应用将被发送过来的请求激活。它会渲染整个页面呈现给用户，
这个单调乏味的过程将会启动刷新，这是到目前为止我们的 Depot 应用的工作方式。

事实证明，浏览器不是真的那样傻。（谁知道呢？）它能运行代码，所有的现代浏览器都能运行 Javascript 脚本。事实证明，运行在浏览器中的 Javascript 可以在幕后与服务器上的程序交互，更新用户看到的结果。Jesse James Garrett 将这
种风格的交互命名为 Ajax （它曾表示  Asynchronous JavaScript and XML， 但现在仅仅意味着浏览器不那么糟糕）。

浏览器通过 Javascript 与只跟服务器交互相比能做到更多的事。，我们将在迭代 H1 中了解更多。在我们的应用中，简单地、少量地添加 Ajax 到交互去中，就可以为用户做很多工作。而且我们用少量的代码就可以做到。

因为，如果为应用引入 Ajax 技术，我们便可以将购物车展示在侧边栏，不再需要使用单独页面展示，此时通过 Ajax 技术可以只刷新侧边栏的购物车，而不需要刷新整个页面。

无论何时使用 Ajax，从不使用 Ajax 版本的应用，到逐步使用 Ajax 的特性的应用，是个好的开始。对于新手，让我们将购物车从它自己的页面移动到侧边栏中。

## 迭代 F1： 移动购物车

我们的购物车通过 `CartsController` 中的 `show` action 渲染到了相应的 *html.erb* 模板中。现在我们希望把购物车渲染到侧边栏中。这意味着它没有自己的页面，它将作为布局的一部分展示给所有页面。你可以使用 *局部模板* 达到这样的效果。

### 局部模板

编程语言提供了定义函数的功能。一个函数是一块被命名的代码：通过名字触发调用，相应的代码就会被执行。当然，可以给函数传递参数，这就使同一个函数能在许多不同的环境下使用。

Rails 的局部模板可以看做是 views 的一个函数。一个局部模板是在一个单独文件中的简单的 view 代码块。你可以在其他模板或者从一个 controller 中触发（即 `render`）一个局部模板，触发后返回正确的渲染结果。局部模板也如函数一样可以传递参数，所以同样的模板可以渲染出不同的结果。

在本次迭代中将会使用两次局部模板。第一次用于购物车展示，代码如下：

```erb
<%# app/views/carts/show.html.erb %>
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
  <%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sure?' } %>
</article>
```

这里创建了一个表格，表格的每一行都是购物车中一个 line item。每当你完成了一个循环，都应该停下来问问自己，是不是在一个模板中加入了太多的逻辑？这意味着我们可以用局部模板把循环抽象出来（而且后面将会看到，这一操作也为 Ajax 奠定了基础）。通过给特定函数传递一个参数集合来渲染局部模板，这个函数可以针对集合中的每一项数据，自动的触发局部模板的渲染。接下来利用这一特性重写购物车 view：

```erb
<%# app/views/carts/show.html.erb %>
<article>
  <% if notice %>
    <aside id="notice"><%= notice %></aside>
  <% end %>
  <h2>Your Cart</h2>
  <table>
    <%= render(@cart.line_items) %>
    <tfoot>
      <tr>
        <th colspan="2">Total:</th>
        <td class="price"><%= number_to_currency(@cart.total_price) %></td>
      </tr>
    </tfoot>
  </table>
  <%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sure?' } %>
</article>
```

这样看起来就很简单。`render()` 函数会循环任何一个传参给它的集合。局部模板放在另一个模板文件中（默认情况下被渲染对象在相同文件夹下，以 model 名作为模板名）。而且局部模板的名字与常规模板的名字不同，Rails 会自动在局部模板的文件名前缀加一个 *下划线*。这意味着我们需要给自己的局部模板起名叫 *_line_item.html.erb* 然后把它放在 *app/views/line_items* 路径下：

```erb
<%# app/views/line_items/_line_item.html.erb %>
<tr>
  <td class="quantity"><%= line_item.quantity %></td>
  <td><%= line_item.product.title %></td>
  <td class="price"><%= number_to_currency(line_item.total_price) %></td>
</tr>
```

这里发生了一些微小的变化。在局部模板中，我们使用与模板名相同的变量名作为循环体对象。在本例中，局部模板名叫 *line_item*，因此在模板中使用的变量被取名为 `line_item`。

现在我们已经整理好了购物车展示，但是还没有把它移动到侧边栏内。为了做到这一点，我们再去看一下布局文件。我们已经有了一个可以展示 cart 的局部模板，那就可以把它渲染进侧边栏：

`render("cart")`

但是局部模板要去哪寻找 cart 对象呢？一种方法是让它作出假设。在布局中，我们能访问 `CartsController` 设置的 `@cart` 实例变量。所以在布局中调用局部模板的时候是可以工作的。但这像是调用一个函数然后传递一个全局变量作为参数。这种方式可以正常运行，但代码并不美观，而且增加了耦合度（耦合度高会导致你的程序难以维护）。

如今我们对每一项 line item 都有一个局部模板，那我们也这样把 cart 拆开。首先我们创建 *_cart.html.erb* 的局部模板。这个模板基于 *carts/show.html.erb* 创建，但是变量使用 `cart` 替换原本的 `@cart`（注意一个局部模板是可以调用另一个局部模板的）。

```erb
<%# app/views/carts/_cart.html.erb %>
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
  <%= button_to 'Empty cart', cart, method: :delete, data: { confirm: 'Are you sure?' } %>
</article>
```

Rails 有一个 *不要重复你自己（DRY）* 的约定。但是我们刚刚做了重复。两个几乎一样的文件，似乎没有很大的问题——但是如果出现两套逻辑，一套负责调用 Ajax 而另一套逻辑将 JavaScript 无效化，这样就会带来问题。

让我们避免所有类似的问题，就用新的局部模板的渲染替换原始模板中相应的部分：

```erb
<%# app/views/carts/show.html.erb %>
<%= render @cart %>
```

现在我们可以去修改应用布局了，新的侧边栏布局代码如下：

```erb
<%# app/views/layouts/application.html.erb %>
<!DOCTYPE html>
<html>
  <head>
    <title>Pragprog Books Online Store</title>
    <%= csrf_meta_tags %>
    <%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>
  </head>
  <body>
    <header class="main">
      <%= image_tag 'logo.svg', alt: 'The Pragmatic Bookshelf' %>
      <h1><%= @page_title %></h1>
    </header>
    <section class="content">
      <nav class="side_nav">
        <div id="cart" class="carts">
          <%= render @cart %>
        </div>
        <ul>
          <li><a href="/">Home</a></li>
          <li><a href="/questions">Questions</a></li>
          <li><a href="/news">News</a></li>
          <li><a href="/contact">Contact</a></li>
        </ul>
      </nav>
      <main class='<%= controller.controller_name %>'>
        <%= yield %>
      </main>
    </section>
  </body>
</html>
```

注意我们已经给局部模板的 `<article>` 元素包裹了一个 CSS 类 `carts`。这一举动会直接应用我们在 **迭代 E3：完成购物车** 中给定的样式。

下一步，我们必须对 store controller 做出一些改变。我们在访问 store 的 `index` action 时触发布局，这个 action 目前没有设置 `@cart`。快速改一下：

```ruby
# app/controllers/store_controller.rb
class StoreController < ApplicationController
  include CurrentCart
  before_action :set_cart
  def index
    @products = Product.order(:title)
  end
end
```

侧边栏中展示的 cart 的数据是公有，任何页面都会展示它们，但这并不意味着页面表现与这些内容放在哪里无关。事实上，绿底黑字是难以阅读的，因此让我们加入一些规则让侧边栏中的表格更容易阅读：

```scss
// app/assets/stylesheets/application.scss
#cart {
  article {
    h2 {
      margin-top: 0;
    }
    background: white;
    border-radius: 0.5em;
    margin: 1em;
    padding: 1.414em;
    @media (min-width: 30em) {
      margin: 0; // desktop doesn't need this margin
    }
  }
}
```

当你添加一些东西到购物车后，你的侧边栏目录的展示应该如下图：

![index-page](images/11/11-1.png)

我们可以期待 Webby 奖提名了。

### 修改交互

现在购物车已经被我们移至侧边栏，但 Add to Cart 按钮点击后交互也需要变化。按当前的情况分析，当添加商品至购物车时，与跳转到独立页面显示购物车内容相比，刷新当前页面肯定是更好的选择。

这次修改十分简单，只需要在 `create` action 结束时重定向至应用首页即可。

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_index_url }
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

此时如果我们观察单元测试的结果会发现其中有几个失败的测试用例：

```shell
bin/rails test

Run options: --seed 57801
# Running:
...E
Error:
ProductsControllerTest#test_should_show_product:
ActionView::Template::Error: 'nil' is not an ActiveModel-compatible
object. It must implement :to_partial_path.
app/views/layouts/application.html.erb:21:in
`_app_views_layouts_application_html_erb`
```

如果此时你通过 [http://localhost:3000/products](http://localhost:3000/products) 地址访问商品首页，将会显示如下错误页面：

![error-page](images/11/11-2.png)

该页面展示大量有价值的信息，信息将出现错误的源头指向了 `app/views/layouts/application.html.erb` 文件的第 23 行代码，并展示了出现的错误类型。接着我们可以在页面下方的控制台输出 `@cart.line_items` 的结果，控制台会显示 `'nil' is not an ActiveModel-compatible object` 的错误信息。

所以在商品展示的首页 `@cart` 是 `nil`，毕竟我们只在 store controller 中设置了购物车信息。既然已经弄清出现问题的原因，那么就将其修复，避免不存在购物车的界面出现购物车展示错误：

```erb
<!-- app/views/layouts/application.html.erb -->
<nav class="side_nav">
  <% if @cart %>
    <div id="cart" class="carts">
      <%= render @cart %>
    </div>
  <% end %>

  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/questions">Questions</a></li>
    <li><a href="/news">News</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

经过上面的努力，我们的测试终于又一次通过了。想象一下刚刚发生了什么。应用中某一部分新需求导致的逻辑改变，破坏了另一部分的函数实现。如果你不够小心，这种情况在再小的应用哪怕是 Depot 中也会发生。即便你很小心，大型的应用中也会发生这种情况。

保持测试与功能同步是维护应用很重要的一环。Rails 已经尽量让这一环变得容易。敏捷开发者把测试看做是开发工作的一部分。他们中的一部分人甚至会在开始写代码之前先写测试。

那么现在我们有了一个在侧边栏展示购物车的 store 界面。当我们点击添加商品到购物车按钮，页面会重新加载并刷新购物车。然而，如果我们的数据量很大，刷新购物车可能会花点时间。这取决于网络带宽和服务器资源。但好消息是，我们可以使用 Ajax 来优化。

## 迭代 F2： 创建基于 AJAX 的购物车

AJAX 让我们写的代码运行在浏览器中，并且能和基于 server 的应用进行交互。以我们的应用为例，我们希望 `Add to Cart` 按钮幕后调用位于服务器端 `LineItems` 控制器中的 `create`。服务器可以发送 `cart` 的 HTML，然后我们用服务器更新之后的代码替换侧边栏中的 `cart`。

现在我们编写运行在浏览器中 JavaScript 代码；写与此通信的服务器端的代码（通信通常使用例如 JSON 这样的技术）。好消息是，Rails 会对我们隐藏这些。我们使用 Ruby 做所有我们想做的事（而且能通过 Rails 的 helper 方法做大量的支持）。

添加 AJAX 到应用中的技巧是拆分成小步骤。让我们从最基础的开始。改变目录也来发送一个 AJAX 请求到服务端应用，并且服务器端响应发送一个包含 cart 变更的 HTML 片段。

在 index 页面，我们使用 `button_to` 来创建和 `create` 的关联关系。我们想把它替换成发送 AJAX 请求。为了实现它，我们在调用的时候添加了 `remote: true` 参数。

```erb
# app/views/store/index.html.erb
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
            <%= button_to 'Add to Cart', line_items_path(product_id: product), remote: true %>
          </div>
        </li>
      <% end %>
    <% end %>
  <% end %>
</ul>
```

目前，我们已经安排了浏览器发送 AJAX 请求到我们的应用。下一步是让应用返回响应。计划是创建更新之后的 HTML 片段，HTML 片段包含需展示的 cart 信息以及需要在浏览器中展示的 HTML 文档结构，即 DOM 结构，通过操作 DOM，我们让变化呈现在用户眼前。

第一个变化是阻止 `create` 重定向展示 `index`， 如果请求的是 Javascript，我们向 `respond_to` 中添加请求，告知我们需要 js 格式的响应：

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product)
  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_index_url }
      format.js
      format.json { render :show, status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

可能第一次看这样的语法有些惊诧，但它仅仅是一个方法调用。其他方法调用 `format()` -- 像 `html()` --传入一个可选代码块（代码块在 Block 和 Iterators 中讲到过）。刚刚加的代码不用传入代码块，它告诉 Rails 找到 Javascript 模版，并响应和渲染 *app/views/line_items* 目录下的 *create.js.erb* 文件。我们将在 *Selecting a Data Representation* 章节中找到 `respond_to` 的更多细节。

文件名称包含三个部分，`create` 匹配控制器方法， `.js` 表示结果发送到浏览器中执行。`.erb` 表示文件本身被当成模块嵌入到 ruby 语法。

以下是具体实现，我们的模块将在 *app/views/line_items/create.js.erb*.

```erb
# app/views/line_items/create.js.erb
cart = document.getElementById("cart")
cart.innerHTML = "<%= j render(@cart) %>"
```

模板告诉浏览器替换 id 为 cart 的内容，让我们分析它是怎么做到的。

代码的第一行定位中使用 JavaScript 内置的 document 全局变量中的 `getElementById` 函数定位到 id 为 cart 的元素。

下一行代码将 HTML 渲染到 cart 元素下，这也是我们看到的这个文件是一个模板，而不是纯粹的 JavaScript。调用 `@cart` 对象中的 `render()` 函数创建内容。`render` 函数的输出，被名叫 `escape_javascript()` 的 helper 方法执行产生输出，`escape_javascript()` 有一个简便的别名叫 `j()`, 它将 Ruby 字符串转换成可接受的格式输入给 JavaScript。这些内容将被复制给元素的 `innerHTML` 属性， 它将插入到页面中渲染过的 HTML 元素上。

需要注意的是，这个脚本是在浏览器中执行的。仅有的在服务器端执行的是 <% 和 %> 分隔符中间的部分。之后的截图将显示这种有点绕的流程。

它好使吗？这很难在本书中展示出来，但它确实好使。确保你重新加载了 index 页面来拉取远端版本。然后点击其中一个 `Add to Cart` 按钮。你会看见侧边栏中的购物车更新了，并且你不应该看到浏览器重新加载页面的任何提示。你已经创建了一个 AJAX 应用。

### 问题定位

尽管 Rails 让 AJAX 简单了，但并不能确保万无一失。而且因为你要处理很多弱耦合的技术集成，它使 AJAX 的异常很难定位。 这也是逐步添加 AJAX 功能的原因。

当你的应用中不展示任何 AJAX 交互，这有一些提示：
- 你的浏览器中是否有任何特殊的插件来强制刷新页面？有一些浏览器在本地缓存了页面的资源，而且它会干扰测试，现在是个重新加载整个页面的好时机了。
- 是否有报错？检查 `logs` 目录下的 `development.log` 文件。查看 rails server 命令行窗口，有时候一些错误会显示在窗口中。
- 继续查看日志文件，是否请求了 create action ？如果没有，表明您的浏览器没有发送 AJAX 请求。或许你的浏览器禁用了 JavaScript。
- 一些访问者报告他们不得不重新启动他们的应用，来使基于 AJAX 的购物车正常工作。
- 假如您正在使用 IE 浏览器，它可能运行在微软称之为"怪异模式"下，这个模式向后兼容，但也不好使。IE 浏览器切换成标准模式，假如下载的页面第一行是恰当的文档头部（DOCTYPE），它会更好的支持 AJAX。我们的布局就使用了它"：
```HTML
<!DOCTYPE html>
```

### 客户永不满意
我们自己觉得非常满意。我们手动改了很多行的代码，从无聊的旧的 1.0 版本到支持 AJAX 请求的 2.0 版本。完成之后，马不停蹄的叫我们的客户过来审阅。无需任何言语，我们自豪的当着客户的面点击"添加到购物车"按钮，眼巴巴等着客户的赞美。相反地，她看起来很惊诧。她问道，"你把我叫过来是为了展示 bug 吗？"。你点击了按钮，啥也没发生啊。我们很耐心的解释，事实上，这样的事情经常发生。只要看看侧边栏中的购物车就知道了，看到了吗？当我们添加了商品，数量从 4 变成了 5。

"哦"，她说道，"她没注意到左侧"。而且，如果她没有注意到页面更新了，我们的用户也可能注意不到。是时候在用户界面上下点功夫了。

## 迭代 F3：变化高亮

现在在页面上通过 Ajax 标记变化高亮的是一门不太著名的技术：[黄色褪色技术](https://signalvnoise.com/archives/000558.php)
。这门技术通过高亮在浏览器中标记元素：默认会先闪烁黄色背景色，然后逐渐淡出直到背景变回白色。用户点击 Add to Cart 按钮后，数量更新为
2 的那一行数据开始变亮并闪烁。一段短暂的时间后回归原本的背景色。

你可以通过 [CSS 动画](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations)实现这一效果。在
CSS 中，样式类通过 `animation`
属性引用动画。定义动画是通过在一系列的关键帧节点描述元素样式。动画会在浏览器页面加载完成或者元素样式应用成功后执行。这听起来很复杂，但对于这次使用来说，只需要定义开始和结束的关键帧动画。

先让我们看看 CSS 代码。我们已经把代码放在 *app/assets/stylesheets/line_items.scss* 中，该文件是在 *迭代
D2：连接商品到购物车* 中通过 Rails 创建的。

```scss
// app/assets/stylesheets/line_items.scss
@keyframes line-item-highlight {
  0% {
    background: #8f8;
  }
  100% {
    background: none;
  }
}

.line-item-highlight {
  animation: line-item-highlight 1s;
}
```

`@keyframes` 命令定义了一个动画，在本例中动画被命名为 `line-item-highlight`。在动画声明中，我们特别定义了 DOM 元素在关键帧节点的状态。动画开始时（`0%`），元素背景色应该变成高亮色亮绿色。动画结束时（`100%`），取消元素背景色。

下一步我们定义了 CSS 样式类 `.line-item-highlight`，其中使用了 `animation` 属性。该属性接受动画名（就是刚才命名的动画）和动画持续时间，这里我们设置成持续一秒（注意你不一定要把样式类名和动画名取相同的名，但是这可以帮助让你的代码更直观）。

最后一步是在产生变化的 line item 上使用这个样式类。为了实现这一步，我们的 ERB 模板需要知道最新变动的 line item 是哪一个。这需要在 `LineItemsController` 中设置：

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_index_url }
      format.js { @current_item = @line_item }
      format.json { render :show, status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

在 *_line_item.html.erb* 局部模板中，我们检查一下渲染的 line item 是不是最新变化的那一个。如果是，就给它加上刚刚定义的动画样式类：

```erb
<!-- app/views/line_items/_line_item.html.erb -->
<% if line_item == @current_item %>
<tr class="line-item-highlight">
<% else %>
<tr>
<% end %>
  <td class="quantity"><%= line_item.quantity %></td>
  <td><%= line_item.product.title %></td>
  <td class="price"><%= number_to_currency(line_item.total_price) %></td>
</tr>
```

通过上述代码，我们给包裹最新变动的 line item 的 `<tr>` 元素加上 `class="line-item-highlight"`。当浏览器接收到这个被渲染的 HTML 并且把它插入 DOM，会发现最新变动的 line item 具有类 `line-item-highlight`，接着就会触发动画。一切流程都不需要 JavaScript 参与。

把上述改动保存，刷新页面，然后点击 Add to Cart 按钮，我们会看到最新变动的 line item 会开始闪烁淡绿色，渐渐的背景与其他 line item 融合。

但我们还没有完成。我们还没测试任何新增的 Ajax，例如点击 Add to Cart 按钮后发生了什么。不过 Rails 还是为我们的需要提供了帮助。

我们之前就写好了 `should create line_item` 测试，现在新增一个 `should create line_item via ajax` 测试：

```ruby
# test/controllers/line_items_controller_test.rb
test "should create line_item via ajax" do
  assert_difference('LineItem.count') do
    post line_items_url, params: { product_id: products(:ruby).id },
      xhr: true
  end
  
  assert_response :success
  assert_match /<tr class=\\"line-item-highlight/, @response.body
end
```

这个测试的不同之处从命名就可以看出来，内容的差异在于创建 line item 时的调用方式（使用了 xhr 的 post 请求，`xhr` 是 `XMLHttpRequest` 的缩写）——然后再断言响应结果。相比于重定向，我们现在期望一个成功的响应来替换购物车中的 HTML。

如果你插入一句代码 `puts @response.body` 然后重新运行测试，你可以看到 Rails 是如何渲染响应的。是通过调用定义了功能的 JavaScript 函数。简单来说，我们通过浏览器安全地运行了 JavaScript，但是我们需要断言 JavaScript 的内容。最简单的方式就是断言响应中有 `<tr class="line-item-highlight">`。解析 JavaScript 并判断其内部定义的字符串是一件难事，所以现在我们采取上面简单的断言。在 *迭代 H2：测试我们的 JavaScript 功能* 一章中，我们会学到测试 JavaScript 可用性的更好方法。

## 迭代 F4：通过自定义 helper 隐藏空购物车

客户有最后一个要求，现在即使购物车里没有任何东西，它也展示在侧边栏中。我们是否可以在有内容的时候才展示？当然。

事实上，我们有好多种选择，最简单的可能是在购物车有内容的时候，才插入购物车的 HTML 片段。我们能用 _cart 局部模板来实现。

```erb
<% unless cart.line_items.empty? %>
  <h2>Your Cart</h2>
  <table>
    <%= render(cart.line_items) %>
    <tr class="total_line">
      <td colspan="2">Total</td>
      <td class="total_cell"><%= number_to_currency(cart.total_price) %></td>
    </tr>
  </table>
  <%= button_to 'Empty cart', cart, method: :delete, confirm: 'Are you sure?' %>
<% end %>
```

尽管这样编写的代码是能工作的，但是有点奇怪。我们应用的布局在渲染 cart 局部模板，然后根据它有无商品时进行显隐控制，购物车为空时，不进行渲染。假设应用布局中有控制渲染购物车的逻辑，这样将会清晰很多。而局部模板仅在需要的时候展示出来。
我们在应用的布局中实现类似 unless 语句，我们创建一个更通用的 helper 方法来实现它。

helper 方法是能在 view 中可访问的函数，它来处理和 view 相关的逻辑或者代码。在迭代 C3，我们使用了内置的 `number_to_currency()`，你也可以创建你自己的 helper。事实上，抽象复杂处理逻辑到 helper 方法中是个好的做法。

如果你查看 app 目录， 你会发现有八个子目录。

```shell
depot> ls -p app
assets/ controllers/ jobs/ models/
channels/ helpers/ mailers/ views/
```

没什么好惊讶的，helper 方法放置在 helpers 目录下。如果你查看 helpers 目录，将会发现它下面已经有一些文件:
```shell
depot> ls -p app/helpers
application_helper.rb line_items_helper.rb store_helper.rb
carts_helper.rb products_helper.rb
```

Rails Generator 会自动为每一个 controller 创建对应的 helper 方法。 `rails` 命令本身会自动创建 *application_helper.rb* 文件。假如你需要，你可以在对应 controller 中定义你需要的方法。由于方法会被用在布局中，我们把它放在 *application_helper.rb* 文件中。

我们编写一个名叫 `render_if` 的 helper 方法。它接收一个判断条件和一个渲染对象。如果判断条件成立，它使用内置的 `render()` 方法渲染传入对象，代码如下：

```erb
# app/views/layouts/application.html.erb
<nav class="side_nav">
  <div id="cart" class="carts">
    <%= render_if @cart && @cart.line_items.any?, @cart %>
  </div>
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/questions">Questions</a></li>
    <li><a href="/news">News</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

因为这个 helper 不针对任何具体的控制器，我们将它加入到 *app/helpers* 目录下的 *application_helper.rb* 文件中。

```ruby
# app/helpers/application_helper.rb
module ApplicationHelper
  def render_if(condition, record)
    if condition
      render record
    end
  end
end
```

上述代码使用 `if` 来检查条件，如果条件成立，则调用 `render()`。

另一个需要处理的是 flash 消息， 假如你添加了一个商品到购物车中，然后清除购物车，再添加一个商品；这时候，尽管购物车中有一个商品，你仍然能看见提示消息"你的购物车为空"。使用 AJAX 向页面中插入购物车，我们仅仅只重绘了屏幕上的部分区域，所以 flash 消息还展示在页面上。如果你重新加载页面，提示消息就消失了，但我们可以通过 JavaScript 来隐藏它。

因为在添加商品时，*app/views/line_items/create.js.erb* 文件中的代码会被执行，你可以在这个文件中添加隐藏 flash 消息的代码。消息内容渲染在一个 `ID` 为 `notice` 的 `<p>` 标签里。你可以使用 `getElementById()` 来定位元素；如果它存在，就把它的样式属性 `display` 设置为 `none` ，这是一种设置 CSS 属性的方式。

```js.erb
# app/views/line_items/create.js.erb
cart = document.getElementById("cart")
cart.innerHTML = "<%= j render(@cart) %>"
notice = document.getElementById("notice")
if (notice) notice.style.display = "none"
```

现在我们已经用到了 AJAX 所有的优点，继续清空购物车，再添加一个商品到购物车。

到目前为止，我们聚焦在页面的变化如何能更敏捷的被用户捕捉到。但其他人所做的改变呢？事实证明，它没有听起来那么复杂，多亏了 Rails 的强大特性： `Action Cable`。

## 迭代 F5：通过 Action Cable 广播更新

直到现在，我们的用户还在使用 web 浏览器向 Rails app 请求信息， 而不是直接访问 URL 或者是点击链接或按钮。不通过地址请求而是通过 Rails app 主动向浏览器发送信息也是有可能的。这项技术被叫做 [WebSockets](https://www.w3.org/TR/websockets/)。在 Rails5 之前，设置这项功能是非常复杂的，但是 Rails5 提供了 Action Cable，这项技术大大简化了向所有连接浏览器推送数据的过程。

用户浏览商品目录时发生的价格变化可以用 Action Cable 和 WebSockets 来广播。为了让你看到为什么需要这么做，你试着在两个浏览器窗口或标签页中打开 Depot 应用。在第一个窗口展示商品目录。第二个窗口更新商品价格。回到第一个窗口把刚刚那条商品加入购物车。重点来了，购物车中的商品是新价格，而商品目录中仍然展示曾经的价格，这种差异如下图所示。

![](images/11/11-3.png)

我们与客户讨论了这个问题。她同意展示在购物车中的商品保持最新价格，但是她也想商品目录中的价格保持同步。这个问题已经达到了 Ajax 能够做到的极限。目前为止，服务器都只能被动响应请求，不能主动发起更新。

2011 年，互联网工程任务小组（IETF）发布了一个双向 WebSocket 协议的标准。Action Cable 同时提供了客户端的 JavaScript 框架和服务端的 Ruby 框架，并且将两者在 Rails 应用中无缝整合成一个 WebSocket 协议。这使得像实时更新这样的功能可以很容易地添加到你的 Rails 应用中，而且性能良好、可扩展。

使用 Action Cable 只需要三步：创建一个通道，广播一些数据，接收这些数据。至于现在，不要太惊讶，Rails 有一个生成器可以完成上面的大部分工作（上面三步中的两步）：

```shell
depot> bin/rails generate channel products
    invoke test_unit
    create test/channels/products_channel_test.rb
    create app/channels/products_channel.rb
  identical app/javascript/channels/index.js
  identical app/javascript/channels/consumer.js
    create app/javascript/channels/products_channel.js
```

创建通道的方式是通过更新 *app/channels* 中创建的文件实现的：

```ruby
# app/channels/products_channel.rb
class ProductsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "products"
  end
  
  def unsubscribed
    # Any cleanup needed when channel is unsubscribed
  end
end
```

上面代码中比较重要的部分是类名（`ProductsChannel`）与数据流名（`products`）。一个通道是有能力支持多条数据流的（例如，一个聊天应用可以存在许多聊天室），但是现在我们还只需要一条数据流。

通道可能会有一些安全问题，因此在开发环境 Rails 默认只允许 localhost 访问通道。如果你在多台机器上开发，必须禁用这一选项。通过在环境配置 *config/environments/development.rb* 中添加一行代码：

```ruby
config.action_cable.disable_request_forgery_protection = true
```

下一步，我们就要在每一次产生变化的时候广播整个目录。我们可以选择只发送部分目录，或是任何我们想要的数据，但是我们已经有了一个目录的 view，所以我们也可以直接使用它：

```ruby
# app/controllers/products_controller.rb
def update
  respond_to do |format|
    if @product.update(product_params)
      format.html { redirect_to @product, notice: 'Product was successfully updated.' }
      format.json { render :show, status: :ok, location: @product }
      @products = Product.all.order(:title)
      ActionCable.server.broadcast 'products', html: render_to_string('store/index', layout: false)
    else
      format.html { render :edit }
      format.json { render json: @product.errors, status: :unprocessable_entity }
    end
  end
end
```

需要注意的是我们已经以产品名对产品列表进行了排序，使用的是 Active Record 的 `order()` 函数（*第19章：Active Record* 中会进行更多的讨论）。这么做的原因是当我们为变化的一条数据而替换整个 view 的时候，我们希望目录以同样的顺序展示。

这也意味着我们需要修改 `ProductsController` 中的 `index()` 函数进行排序。我们要做出下面改动：

```ruby
# app/controllers/products_controller.rb
def index
  @products = Product.all.roder(:title)
end
```

现在我们已经确保了目录顺序不变，接下来看看数据更新时页面如何重新渲染。我们使用的还是 *store/index* 这个 view，它需要 `@products` 实例变量中设置好一个产品列表。我们调用 `render_to_string()` 来渲染 view，传递参数 `layout: false`，因为我们只想渲染这个 view 而非整个页面。广播信息通常是 Ruby 的哈希，传播时被转换成 JSON 而接收端被处理成 JavaScript 对象。在上面的例子中，我们使用 `html` 作为字段名。

最后一步是由客户端接受数据。这里涉及到监听通道以及定义如何处理接收到的数据。

因为这一过程发生在浏览器中，所以需要写一些 JavaScript 代码。幸运的是 Rails 已经在 *app/javascript/channels/products_channel.js* 中为我们生成了一个框架。被生成的类中包含三个函数：`connected()`，`disconnected()`，`received()`。我们要关注的是 `received()`，因为这个回调函数会在接收到通道发送的数据后触发。

我们将在这个通道上只发送数据，而不是处理命令，所以这样做是安全的。

数据中的 `html` 属性包含了用于更新的 HTML。然后再通过 `querySelector()` 方法定位页面中类名为 `store` 的 `main` 元素（你可以回顾迭代 A2 中动态添加 controller 名称为 `main` 元素类名的方法）。通过元素名称和类名定位元素是为了避免其他页面也有同样的元素名，出现覆盖情况。不过此时我们只想替换应用首页中的产品分类，所以需要检查通过 `querySelector()` 是否获取期望的元素，再将 `data.html` 通过 `innerHTML` 插入页面。

```js
// app/javascript/channels/products_channel.js
import consumer from "./consumer"

consumer.subscriptions.create("ProductsChannel", {
  connected() {
    // Called when the subscription is ready for use on the server
  },
  disconnected() {
    // Called when the subscription has been terminated by the server
  },
  received(data) {
    const storeElement = document.querySelector("main.store")
    if (storeElement) {
      storeElement.innerHTML = data.html
    }
  }
});
```

当浏览器与通道连接和断开时会分别调用 `connected()` 和 `disconnected()` 方法，通常你可以不实现这两个方法。

为了开启 Action Cable 进程（并在启动该进程后获取配置变化），接着重启服务器。此时你第一次访问 Depot 页面时服务器窗口会出现新的信息。
```
Started GET "/cable" for ::1 at 2016-03-13 11:02:42 -0400
Started GET "/cable/" [WebSocket] for ::1 at 2016-03-13 11:02:42 -0400
Successfully upgraded to WebSocket (REQUEST_METHOD: GET,
HTTP_CONNECTION: keep-alive, Upgrade, HTTP_UPGRADE: websocket)
ProductsChannel is transmitting the subscription confirmation
ProductsChannel is streaming from products
```

接着在浏览器中更新某本书籍的价格，紧接着会看见其它开启 Depot 首页的浏览器中对应书籍的价格也发生了变化。

## 我们刚刚做了什么

在本次迭代中，我们为购物车添加了 AJAX 支持。
- 我们把购物车移到了侧边栏中。然后我们更改了 `create action` 来重新展示目录页面。
- 我们使用 `remote: true` 属性来配置 `LineItemsController.create()` 使用 AJAX。
- 然后我们使用 ERB 模板来创建在客户端（浏览器）中执行 JavaScript。
- 我们编写了一个 helper 方法，只有购物车中有商品时，才会渲染。
- 在 product 发生变化时，我们使用 Action Cable 和 JavaScript 来更新目录页的展示。
- 我们编写测试验证，不仅仅包含创建 line item，还有内容的请求和响应。

关键是增量添加 AJAX 风格的开发。开始一个传统的应用，然后逐个添加 AJAX 特性。AJAX 可能难调试；通过逐步添加的方式，一旦应用发生异常，停止工作，会相对容易定位问题。正如你看到的，从传统应用开始，可以更容易的在同一代码库中支持 AJAX 和非 AJAX 行为。

最后，这有些提示。受限，如果你计划做大量的 AJAX开发时，你或许需要非常熟悉浏览器 JavaScript 调试工具和 DOM 检查器，像火狐浏览器的 Firebug，IE 浏览器的 Developer Tools，谷歌浏览器的 Developer Tools，Safari 浏览器的 Web Inspector，Opera 浏览器的 Dragonfly。其次，火狐浏览器的 NoScript 插件使得检查 JavaScript 或非 JavaScript 的操作简单。另一些人则发现在开发时运行两种不同的浏览器很有用——在一个中启用JavaScript，在另一个中禁用。然后，随着新特性的添加，这两个浏览器都指向它，而不管JavaScript的状态如何，将确保您的应用程序可以工作，

## 自习天地

这里有些自己能尝试的东西：
- 用户通过重绘整个目录清空购物车，购物车这时候就被隐藏了。你能否通过 AJAX 请求来移除购物车，而页面不用重新加载？
- 在购物车每一项商品的后面添加一个按钮，当按钮被点击时，它应当调用一个 action 来减少商品数量，当商品数量减到 0 时，删除购物车中的商品。先不用 AJAX 实现它，然后使用 AJAX 实现。
- 使图片可点击，点击之后，将对应商品添加到购物城中。
- 当 product 发生变化时，突出显示在接收广播消息变化的商品。
