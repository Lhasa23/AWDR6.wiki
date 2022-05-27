总而言之，上面的迭代都是成功的。我们收集了客户的初始需求，动手罗列出了基本工作流，解决了第一次数据通信，最后把 Depot 应用的管理页面组合到一起。这些工作并没有用到多少代码。同时我们还加入了一个小小的但还在持续完善的测试模块。

这些迭代的结果让我们有底气继续开始下一个任务。我们与客户探讨了开发的优先级，她说她更愿意首先站在买家的角度看待应用。 所以我们下一个任务将是展示商品目录。

站在开发者的角度这个要求也很合理。我们已经将产品信息安全存入数据库里，现在确实需要将它们直接展示出来。这也将给我们后续开发购物车部分提供基础思路。

我们也该借鉴之前在产品任务管理过程中所做的工作。目录展示是更加完备的产品列表。

最终，我们也需要同步为 model 加入单元测试，以及为 controller 加入功能性测试。

## 迭代 C1: 创建一个目录列表

我们已经创建了 products controller，以便于卖家来管理 Depot 应用。现在也是时候创建第二个 controller，提供针对买家的交互。我们把这个 controller 取名为 `Store`：

```shell
depot> bin/rails generate controller Store index
  create app/controllers/store_controller.rb
  route get 'store/index'
  invoke erb
  create app/views/store
  create app/views/store/index.html.erb
  invoke test_unit
  create test/controllers/store_controller_test.rb
  invoke helper
  create app/helpers/store_helper.rb
  invoke test_unit
  invoke assets
  invoke scss
  create app/assets/stylesheets/store.scss
```

在前面的章节中，我们使用 `generate` 命令创建 controller 时也生成了与其关联的 scaffolding 来管理 products。这里我们再次使用这条命令创建一个 controller（`StoreController` 类在 *store_controller.rb* 文件中），这个 controller 只包含一个 action 函数 `index()`。

这时所有事情都随着上面那条命令的成功而被设置好了，不信的话可以访问 [http://localhost:3000/store/index](http://localhost:3000/store/index)，但是我们可以做的更好。首先简化一下 URL 来让买家通过根路径就能访问到这个页面。我们在 *config/routes.rb* 文件中完成这个配置：

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root 'sotre#index', as: 'store_index'
  resources :products
  # For details on the DSL available within this file, see
  # https://guides.rubyonrails.org/routing.html
end
```

我们已经将 `get 'store/index'` 这一行替换为了一个定义根路径的函数调用，随后我们加了可选参数 `as: 'store_index'`。后者会告知 Rails 来创建 `store_index_path` 以及 `store_index_url` 两个访问函数，让我们的现有代码和测试能够正常运行。现在我们访问 [http://localhost:3000/](http://localhost:3000/)，可以看到如下截图。

![](images/8/8-1.png)

虽然这个改动没什么大用处，但是至少我们学习到了系统的每一部分是如何奇怪且正确的组合起来。再不济我们也能学到如何寻找模板文件然后优化这个页面。

让我们把数据库中的全部商品用列表展示出来开始。虽然我们都清楚要想实现将数据转变成目录列表，我们将会做很多未知的事情，但目前我们还是一点点来做吧。

我们应该将商品列表从数据库中取出来，然后使这些数据可用于代码并最终在视图上展示成一个表格。这意味着我们必须修改 *store_controller.rb* 文件中的 `index()` 函数。编程是在抽象的层面上进行的，所以我们先假设可以向 model 请求商品数据列表：

```ruby
# app/controllers/store_controller.rb
class StoreController < ApplicationController
  def index
    @products = Product.order(:title)
  end
end
```

我们向客户询问她对展示成列表的商品是否有偏爱的排序规则，然后我们共同决定先使用按字母顺序排序来看看效果如何。我们通过在代码中加入 `order(:title)` 用来请求 `Product` model。

现在我们需要写 view 层的模板。修改 *app/views/store* 文件中的 *index.html.erb* 文件。（要记住 view 的文件路径名是由 controller 名 [*store*] 以及 action 名 [*index*] 组成。*.html.erb* 意思是一个 ERB 模板被处理成 HTML。）

```erb
<%# app/views/store/index.html.erb %>
<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>

<h1>Your Pragmatic Catalog</h1>

<ul class="catalog">
  <% @products.each do |product| %>
    <li>
      <%= image_tag(product.image_url) %>
      <h2><%= product.title %></h2>
      <p>
        <%= sanitize(product.description) %>
      </p>
      <div class="price">
        <%= product.price %>
      </div>
    </li>
  <% end %>
</ul>
```

对商品描述使用 `sanitize()` 函数。函数允许我们安全的为商品描述添加样式，让它更加吸引客户的兴趣。

我们也使用了 helper 函数 `image_tag()`。它会生成一个 HTML `<img>` 标签，函数的参数传递图片地址。

下一步我们加入样式，就像是我们在 *迭代A2* 中所做的一样，我们已经配置了 StoreController 生成的根页面的类名为 `store`：

```scss
// app/assets/stylesheets/store.scss
// Place all the styles related to the Store controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: https://sass-lang.com/

.store {
  max-width: 80em;
  ul.catalog {
    border-top: solid 0.250em;
    list-style: none;
    padding: 0;
    margin: 0;
    li {
      padding: 1em;
      margin: 0;
      border-bottom: solid thin #ddd;

      // This makes sure our <li> has enough height
      // to hold the entire image, since it's floated
      &::after {
        clear: both;
        content: " ";
        display: block;
      }
      img {
        float: left;
        padding: 1em;
        margin-right: 1em;
        margin-bottom: 1em;
        box-shadow: 0.176em 0.176em 0.354em 0 rgba(0,0,0,0.75);
      }
      .price {
        font-size: 1.414em;
      }
    }
  }
}
```

刷新页面后我们看到的商品展示列表将如下截图所示。这个页面还是很基础，而且好像少了什么东西。客户走进来跟我们一起思考缺了什么内容，然后她指出她还想要一个好看的横幅以及一个侧边栏。

![catalog list](./images/8/8-2.png)

在真实开发过程中，我们可能需要设计师来参与设计。但是程序网页设计师不知道去哪里的海滩度假了并且最近都不会回来，所以我们先在这放置一些占位符。现在是时候开始下一次迭代了。

## 迭代C2：添加页面布局

典型的网站往往有着相似的布局，设计师创建了放置内容的标准模板。需要做的工作是修改布局页面，装饰所有的商品页面。

到目前为止，对名为 *application.html.erb* 的文件只做了较小的更改：在迭代 A2 中添加了一个类。因为这个文件作用于所有不提供布局的 view 和 controller，所以能通过编辑此文件提升整个网站的外观和质感。尽管设计师最终设计的是独立的部分，通过在布局页面中放置占位符，实时修改占位符内容即可提升开发体验。

更新文件并定义一个横幅和一个侧边栏。

```erb
<%# app/views/layouts/application.html.erb %>

<!DOCUTYPE  html>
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

除了常见的 HTML 元素，布局页面中有三个 Rails 特有的写法， 即 Rails 中用于生成样式表 link 标签的 `stylesheet_link_tag()` 辅助方法，指定启用 Turbolinks 的选项，Turbolinks 能在后台透明地处理、加速页面更改渲染；用于生成加载 script 的 `javascript_pack_tag()` 方法。

还有用于设置防止跨站伪造请求的幕后数据的 `csrf_meta_tag` 方法，当在 *Chapter 12* 增加表单时，这就很重要了。

在 body 中，通过更改实例变量 `@page_title` 的值来设置页面头部，`@page_title` 的默认值为空，也就意味着，为空的时候不会渲染成 H1，但是所有的 controller 都可以重写 `@page_title` 的值。当请求特定页面时，调用 yield，Rails 会将页面替换成特定 view 的内容，在此处，特定的 view 就是 *index.html.erb* 文件， 这一点非常神奇。

为了让程序正常运行， 首先将文件 *application.css* 重命名成 *application.scss*。假如没有像自习天地中建议的那样操作过 Git，现在是一个实践的好机会，使用 git mv 命令来重命名文件。不管是通过 Git，还是通过操作系统命令进行重名，将以下内容加入到文件中去。

```scss
// app/assets/stylesheets/application.scss

/*
 * This is a manifest file that'll be compiled into application.css,
 * which will include all the files listed below.
 *
 * Any CSS and SCSS file within this directory, lib/assets/stylesheets,
 * or any plugin's vendor/assets/stylesheets directory can be
 * referenced here using a relative path.
 *
 * You're free to add application-wide styles to this file and they'll appear
 * at the bottom of the compiled file so the styles you add here take
 * precedence over styles defined in any other CSS/SCSS files in this
 * directory. Styles in this file should be added after the last require_*
 * statement. It is generally better to create a new file per style scope.
 *
 *= require_tree .
 *= require_self
 */

body {
  margin: 0;
  padding: 0;
}
header.main {
  text-align: center; // center on mobile
  @media (min-width: 30em) {
    text-align: left; // left align on desktop
  }
  background: #282;
  margin: 0;
  h1 {
    display: none;
  }
}

.content {
  margin: 0;
  padding: 0;

  display: flex;
  display: -webkit-flex;
  flex-direction: column; // mobile is horizontally laid out
  -webkit-box-orient: vertical;
  -webkit-box-direction: normal;

  @media (min-width: 30em) {
    flex-direction: row;  // desktop is vertically laid out
    -webkit-box-orient: horizontal;
  }

  nav {
    padding-bottom: 1em;
    background: #141;
    text-align: center;  // mobile has centered nav
    @media (min-width: 30em) {
      text-align: left; // desktop nav is left-aligned
      padding: 1em;     // and needs more padding
    }
    ul {
      list-style: none;
      margin: 0;
      padding: 0;
      @media (min-width: 30em) {
        padding-right: 1em; // give desktop some extra space
      }
      li {
        margin: 0;
        padding: 0.5em;
        text-transform: uppercase;
        letter-spacing: 0.354em;
        a {
          color: #bfb;
          text-decoration: none;
        }
        a:hover {
          background: none;
          color: white;
        }
      }
    }
  }
  main {
    padding: 0.5em;
  }
}
```

正如注释描述的那样，本文件将通 `require_tree` 指令自动囊括当前目录下及其子目录下所有的样式变量。

可以使用 `style_link_tag()` 方法单独列举出来需要的私有变量，但是因为它是整个应用的布局，同时它也会加载所有的样式表，所以目前是单独放置。

页面的设计非常小了，尽管已经加了很多内边距、外边距以及其他指令来保证页面的侧边导航和主体内容布局得当。使用的有些值可能会有点奇怪（比如说，0.354em ），但所有都应该运行正常。 在任何时候，当需要使用内边距、外边距或者任何其他大小时，可以使用任意一个设置好的大小，来确保布局一直是得当的。

文件重命名之后，可以大量运用 Sass。Sass 允许嵌套地使用 CSS 规则，来约束在何处生效。例如，在不运用 Sass 的情况下设置 content 类下 nav 标签下的 ul 标签 list-style 属性为 none，需要我们这么写。

```css
  .content nav ul {
    list-style: none;
  }
```

对于任何正常（合理）数量 CSS， 这将变得非常难维护和理解， Sass 允许如下嵌套。

```scss
  .content {
    nav {
      ul {
        list-style: none;
      }
    }
  }
```

Sass 也支持 *media query（媒体查询）*，通过媒体查询能够为移动端和 PC 端设置不同的样式。

刷新页面，浏览器窗口看起来像以下截图相同。它不会赢得任何设计奖项，但它大致的向用户展示了页面最终的样子。

![catalog list](./images/8/8-3.png)

样式表使用了移动优先（mobile-first）的方法进行设计。移动优先指的是默认样式在移动设备上看起来更好。尝试缩小浏览器窗口的宽度（或者进入浏览器响应式设计模式）来查看移动端的设计。使用媒体查询来调整比移动端更大的设备。
这可能让人感觉落后了，但是越来越多的人将会通过移动端，而不是桌面电脑访问我们的站点。除此之外，绝大多数的移动端设计在桌面上也工作良好。

查看页面，发现价格展示有一个小问题，数据库将价格存成了数字，但要将其展示成美元和美分。价格是 12.34 时，应该展示成 $12.34；13 需要展示成 $13.00。这个问题，接下来将会解决此问题。

## 迭代 C3: 使用 helper 方法格式化价格

通过 Ruby 的 `sprintf()` 方法可以格式化价格，我们可以选择直接在 view 中使用此方法，如下：

```erb
<%= sprintf("$%0.02f", product.price) %>
```

虽然上述方式也实现了功能，但我们在 view 中混入了关于货币格式化的逻辑。如果后续我们想在多个地方展示商品的价格，或者对价格显示国际化，维护相应的逻辑将困难重重。

其实我们可以使用 helper 方法格式化价格，Rails 的 `number_to_currency()` 就是一个合适的方法。

在 view 中我们只需要将此方法作为普通方法调用即可，如下：

```erb
<%# app/views/store/index.html.erb %>

<div class="price">
  <%= number_to_currency(product.price) %>
</div>
```

当我们刷新页面后，将会如下图一样更加友好地显示价格。

![](images/8/8-4.png)

尽管界面看起来已经很不错了，但我们还有未完成之事，比如应该为这些新功能添加测试，特别是在为 model 添加了业务逻辑之后。

## 迭代 C4: controller 的功能测试

根据当前的开发情况，在我们编写新测试之前需要确认原先的测试没有被破坏。要谨记在为 model 添加验证逻辑后，我们会再次运行测试保证没有问题。

现在一切准备妥当，虽然我们添加了许多功能，但并没有破坏已有的业务，不过还是需要为新功能添加测试。

测试 model 使用单元测试即可，因为我们只需要比较测试相应方法后的结果是否符合期望。但 controller 涉及一次服务的请求和响应，所以需要使用 **functional test（功能测试）** 验证 model、view 和 controller 能够正常协作。请不要忧虑，因为 Rails 已经为你准备好了一切。

我们先看看 Rails 生成的功能测试：

```ruby
# test/controllers/store_controller_test.rb

require 'test_helper'

class StoreControllerTest < ActionDispatch::IntegrationTest
  test "should get index" do
    get store_index_url
    assert_response :success
  end
end
```

`should get index` 请求了 store_index_url，并且断言这是一个成功的响应。这作为一个功能测试的开始已经足够，但我们还想验证响应中是否包含对应的 layout、商品信息及数字是否格式化。让我们看看下面的代码。

```ruby
# test/controllers/store_controller_test.rb

require 'test_helper'

class StoreControllerTest < ActionDispatch::IntegrationTest
  test "should get index" do
    get store_index_url
    assert_response :success
    assert_select 'nav.side_nav a', minimum: 4
    assert_select 'main ul.catalog li', 3
    assert_select 'h2', 'Programming Ruby 1.9'
    assert_select '.price', /\$[,\d]+\.\d\d/
  end
end
```

我们添加的这四行代码将验证请求返回的 HTML 内容，它们使用 CSS 选择器相同的表示方式。回顾一下，以一个井号（#）开头的选择器会匹配 `id` 属性；以一个句点（.）开头的选择器会匹配 class 属性；没有前缀的选择器会匹配标签名称。

所以第一个 select 断言会查找一个元素，这个元素是由 class 为 `side_nav` 的 `nav` 元素包含的 `a` 元素。这个测试验证了选择器命中的元素至少是 4 个。`assert_select()` 是一个十分强大的方法，不是吗？

接下来的 3 行断言验证了展示的商品信息。这 3 行代码中的第一行验证了 `mian` 元素中 class 为 `catalog` 的 `ul` 包含了 3 个 `li` 元素。下一行断言验证了 `h2` 元素应该包含之前保存的 Ruby 书籍标题。最后一个断言验证了价格的格式是否正确。这些断言都是基于编写在 fixtures 中的测试数据：

```yml
# test/fixtures/products.yml

# Read about fixtures at
# https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  title: MyString
  description: MyText
  image_url: lorem.jpg
  price: 9.99

two:
  title: MyString
  description: MyText
  image_url: lorem.jpg
  price: 9.99

ruby:
  title:       Programming Ruby 1.9
  description:
    Ruby is the fastest growing and most exciting dynamic
    language out there.  If you need to get working programs
    delivered fast, you should add Ruby to your toolbox.
  price:       49.50
  image_url:   ruby.jpg
```

或许你已经注意到，`assert_select()` 方法主要是基于第二个参数的类型进行验证。如果第二个参数是个数字，它表达的就是元素数量。如果是一个字符串，它表示元素内容应与之相同。正则表达式也是一种十分有用的参数类型，我们在最后一个断言中使用了它。通过正则表达式验证价格中包含美元符号，其后会跟随多个数字与逗号的组合，最后以两位小数结尾。

在继续下一节的学习前，还有个知识点需要了解。本节讲述的验证方法和功能测试都只是测试 controller 的行为，它们并不会对已经存在数据库或 fixtures 中的数据产生任何影响。

我们只是使用了 `assert_select()` 的皮毛，相关详情可以查阅在线的 api 文档。

在这几行代码中我们编写许多断言，通过运行功能测试我们可以亲眼见证它的具体效果。

```bash
bin/rails test:controllers
```

现在我们不仅拥有了商店的首页，而且还编写了测试以保证 model、view 和 controller 如我们预期的一样运行。虽然听上去工作量挺大，但多数是 HTML 和 CSS 代码，它们并不需要许多测试。接下来，我们将通过一些手段保证商店首页能够经受大量用户访问的考验。

## 迭代 C5：部分结果的缓存

假如一切按计划进行，目录页面会成为整个网站的瓶颈。为了响应来自页面的请求，我们将要从数据库中获取数据，并逐一渲染。我们有更好的处理方式。毕竟目录不会频繁更改，所以没有必要对每个请求从头开始开始处理。

我们明白我们需要做的，首先把开发环境的缓存配置打开，为了处理简单，Rails 提供了一个手输命令--开启和关闭开发环境的缓存。

```bash
depot> bin/rails dev:cache
```

请注意，执行这个命令将自动重启服务。

接下来， 我们需要计划开发任务。思考一下，我们只需要在 product 数据发生变化的时候重新渲染，甚至只需要真正发生变化的时候，因此需要对模板做出两个小的调整。

首先，标记出 product 发生变化时，需要更新的模板；其次，在需要更新的模板中标记出 product 发生变化时，需要更新的部分。

```erb
<!-- app/views/store/index.html.erb -->
<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>
<h1>Your Pragmatic Catalog</h1>
<ul class="catalog">
  <% cache @products do %> ➤
    <% @products.each do |product| %>
      <% cache product do %> ➤
        <li>
          <%= image_tag(product.image_url) %>
          <h2><%= product.title %></h2>
          <p>
            <%= sanitize(product.description) %>
          </p>
          <div class="price">
            <%= number_to_currency(product.price) %>
          </div>
        </li>
      <% end %> ➤
    <% end %>
  <% end %> ➤
</ul>
```

另外 cache 包裹的部分， 我们通过 each 与数据进行关联：所有店铺和个人的产品数据在此被渲染，只要产品数据发生变化，就会重新被渲染。

被包裹起来的部分， 可以任意层级地嵌套， 这也是在社区被称之为“俄罗斯套娃”缓存的原因。

基于此， 我们就做完了，Rails 会自动处理剩下的部分， 包含存储管理、淘汰旧数据的时机。如果你感兴趣，可以调整各种配置， 来选择使用何种存储持久化缓存。现在不需要担心它， 但或许可以在 Ruby On Rails 文档中收藏缓存这一章节。

就验证这项工作而言，你需要知道此场景背后 Rails 做了什么， 返回 Rails 服务窗口， 刷新页面并观察服务窗口发生了什么。 第一次加载页面时，应该会看见一些正在加载的 product 数据的 SQL --诸如此类的 ` Product Load (0.2ms) SELECT "products".* FROM "products" ORDER BY "products"."title" ASC. `。当你在此再次刷新页面时，它仍在在工作，但你不会看见 SQL 运行。 你应该会看见 Rails 执行检验缓存是否过期的 SQL 语句，类似这样 `SELECT COUNT(*) AS "size", MAX("products"."updated_at") AS timestamp FROM "products".`。 如果你还不相信， 可以在文件 `config/environments/development.rb` 中添加被称之为 ` enable_fragment_cache_logging` 配置项。以下是例子。

```ruby
# Enable/disable caching. By default caching is disabled.

if Rails.root.join('tmp/caching-dev.txt').exist?
  config.action_controller.enable_fragment_cache_logging = true
  config.action_controller.perform_caching = true
  config.cache_store = :memory_store
  ...
```

以上配置需要重启服务才能生效， 重启服务之后， 你会看到诸如此类的日志信息。

```
Read fragment views/products/1-20170611205537670088/cb43383298…
Write fragment views/products/1-20170611205537670088/cb4338329…
Read fragment views/products/3-20170611204944061952/cb43383298…
Write fragment views/products/3-20170611204944061952/cb4338329…
Read fragment views/products/2-20170611204944059695/cb43383298…
```

一旦确认缓存生效，在开发环境中关闭缓存， 这样模板的进一步变化立即可见。

```bash
depot> bin/rails dev:cache
```

再一次地等待服务重启完毕，确认模板保存之后立即可见。

## 我们刚刚做了什么

我们已经整合起来了基础的商品目录展示。具体步骤如下：

1. 创建一个新的 controller 处理顾客的核心交互。
2. 实现 `index()` action。
3. 在 `Store` controller 中调用了 `order()` 函数，用于控制在网页中陈列出来的商品目录顺序。
4. 实现一个 view（一个 *.html.erb* 文件）和一个布局（另一个 *.html.erb* 文件）来容纳 view。
5. 使用一个 helper 函数对价格进行格式化。
6. 使用 CSS 样式表。
7. 为 controller 写功能测试。
8. 实现为页面的某些部分做缓存。

现在是时候复习一下上述工作然后准备做下一个任务：制作购物车！

### 自习天地

下面是一些你可以自己试着做一下的工作：

- 向侧边栏中加入日期和时间。没必要实时更新，只是显示页面展示时的时间。
- 试试为 `number_to_currency` helper 函数设置可选参数，然后查看这些参数对你的目录列表有什么影响。
- 使用 `assert_select` 为商品管理应用写一些功能性测试。这些测试需要放置在 *test/controllers/products_controller_test.rb* 文件中。
- 一个小提醒：一个迭代的结束正好是使用 Git 保存你的工作的好时候。如果你照做了之前的章节，那你现在已经具备了 Git 的基础知识。
