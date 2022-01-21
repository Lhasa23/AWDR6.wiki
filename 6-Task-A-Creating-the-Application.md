我们的第一个开发任务是创建一个 web 供我们维护商品信息——创建新商品，编辑已有商品，删除不再需要的商品等等。我们会在多个小迭代内进行开发，这里的“小”意思是可以以分钟计量。一个典型的迭代包括许多步骤，比如迭代 C，就包含了步骤 C1，C2，C3等等。在本个迭代中包含了两步。

让我们开始吧。

## 迭代 A1: 创建商品维护应用

Depot 应用的核心是一个数据库。在正式开发之前先安装、配置、测试好数据库，可以减少后续很多令人头疼的问题。如果你还不确定自己想要什么，那就全部使用默认配置，这会让一开始的开发变得简单。如果你确切的知道自己需要什么，Rails 也提供了十分简单的方法来制作你的配置。

### 创建一个 Rails 应用

在章节 *创建一个新应用 Page21* 中，你已经学会了如何创建一个新 Rails 应用。在这里我们进行同样的操作。先去命令行，然后输入 `rails new` 后接我们的项目名。从这里开始，我们的项目叫做 **depot**，所以你要确保所在目录下不存在同名文件夹，然后输入以下代码：

```shell
work> rails new depot
```

执行命令后我们可以看到命令行滚动着出现了一大串输出。当滚动停止以后，我们发现所在目录下出现了一个新文件夹——**depot**。这个文件夹就是我们将来的工作区：

```shell
work> cd depot
depot> ls -p
app/            db/          node_modules/     README.md yarn.lock
babel.config.js Gemfile      package.json      storage/
bin/            Gemfile.lock postcss.config.js test/
config/         lib/         public/           tmp/
config.ru       log/         Rakefile          vendor/
```

当然，Windows 用户要使用 `dir /w` 指令而不是 `ls -p`。

### 创建一个数据库

对于本应用，我们将使用开源的 SQLite 数据库（如果你跟随本书学习编写代码，那这个数据库将是必需）。我们使用 SQLite version3。

SQLite3 是 Rails 开发中的默认数据库，并且已经在本书的 *第一章 安装 Rails Page3* 中完成了安装。使用 SQLite3 创建数据库没有必要的步骤，也不需要特定的帐号和密码来登陆。现在你可以体验到顺其自然的好处（或者，“约定大于配置”，这是 Rails 百说不厌的格言）。

如果对你来说使用其他数据库服务更重要，那么接下来的创建数据库和访问授权的命令将会不同。你可以在[使用 Ruby on Rails 指南来配置你的 Rails 应用](http://guides.rubyonrails.org/configuring.html#configuring-a-dat)的数据库配置部分找到一些帮助性文档。

### 生成一个 Scaffold

回到 *第五章 Depot 做了什么 -> 数据 Page67* 中我们对于应用数据的初始猜想，我们草拟了 `products` 表中的内容。现在让我们实现它。我们需要创建：一个数据表，一个 Rails `model` 让我们的应用可以使用这个表，一堆 `views` 来装饰用户使用的接口，一个 `controller` 来组织这个应用。

接下来，让我们开始创建这些 model、views、controller，然后向数据库中迁移 `products` 表。在 Rails 中，一条命令可以完成上述全部操作，这条命令控制 Rails 生成一个指定 model 的 `scaffold`。不过请注意，在后续的命令中我们将使用单数形式 `Product`。因为 Rails 会自动把一个 model 映射到数据库表中，并且会以 model 类名的复数形式命名数据库表。在我们的例子中，我们命名一个 model 叫做 `Product`，然后 Rails 会自动把它与一个名叫 `products` 的表相关联。（这一步是怎么做到的呢？开发环境的配置入口在 *config/database.yml*。对于 SQLite3 用户而言，这个文件将放在 *db* 目录下。）

要注意的是，这行命令可能会长到页面无法容纳。想要折行输入一条命令，可以在需要折行的行末输入反斜线 `\` 来表示命令未完成，命令行工具也会继续提示你输入更多的命令。Windows 用户需要用 `^` 代替 `\` ，并且用 `\` 代替 `bin/rails` 里的 `/`：

```shell
depot> bin/rails generate scaffold Product \
        title:string description:text image_url:string price:decimal
invoke active_record
create db/migrate/20190425000001_create_products.rb
create app/models/product.rb
invoke test_unit
create test/models/product_test.rb
create test/fixtures/products.yml
invoke resource_route
route resources :products
invoke scaffold_controller
create app/controllers/products_controller.rb
invoke erb
create app/views/products
create app/views/products/index.html.erb
create app/views/products/edit.html.erb
create app/views/products/show.html.erb
create app/views/products/new.html.erb
create app/views/products/_form.html.erb
invoke test_unit
create test/controllers/products_controller_test.rb
create test/system/products_test.rb
invoke helper
create app/helpers/products_helper.rb
invoke test_unit
invoke jbuilder
create app/views/products/index.json.jbuilder
create app/views/products/show.json.jbuilder
create app/views/products/_product.json.jbuilder
invoke assets
invoke scss
create app/assets/stylesheets/products.scss
invoke scss
create app/assets/stylesheets/scaffolds.scs
```

生成器创建了一堆文件，我们要关注的第一个文件是迁移 `migration` 文件：*20190425000001_create_products.rb*。

一个迁移文件代表着，我们想要对整体数据库或是数据库中的数据作出修改，并且它代表与数据库术语无关的源文件。这些变化会更新数据库 schema 和表中的数据。我们用这些迁移来更新数据库，我们也可以回滚这些迁移。

本书的 *第22章 Migrations on Page413* 才开始对迁移做一个完整的介绍。现在，我们只是对迁移做简单的应用。

迁移数据具有一个 UTC 格式的时间戳前缀（*20190425000001*），一个名字（*create_products*）,和一个文件拓展名（*.rb*，因为这是 Ruby 代码）。

你创建时将会看到自己的时间戳前缀与文中不同。其实本书的时间戳完全是虚构的。实际上你自己的时间戳不可能是连续的；相反，它们反映了迁移创建的时间。

### 应用一个迁移

即使我们已经告诉了 Rails 每一个属性的基础数据类型，但是我们需要继续明确一下价格的类型定义，价格具有 8 位有效数字并且精确到小数点后 2 位：

```ruby
# ./db/migrate/20220114013003_create_products.rb
class CreateProducts < ActiveRecord::Migration[6.1]
  def change
    create_table :products do |t|
      t.string :title
      t.text :description
      t.string :image_url
      t.decimal :price

      t.timestamps
    end
  end
end
```

现在我们结束了修改，接下来我们需要让 Rails 把这个迁移应用到我们的数据库中。我们用命令 `bin/rails db:migrate` 实现这个操作：

```shell
depot> bin/rails db:migrate
== 20220114013003 CreateProducts: migrating ===================================
-- create_table(:products)
   -> 0.0025s
== 20220114013003 CreateProducts: migrated (0.0032s) ==========================
```

这就应用成功了。Rails 会寻找所有还未应用到数据库中的迁移然后应用它们。在我们的例子中，`products` 表将被加入 `development` 环境 *database.yml* 文件中定义的数据库中。

好了，所有的幕后工作都完成了。我们把 Depot 应用布置成为一个 Rails 项目。我们创建并配置了开发环境数据库，使我们的应用能成功链接到它。我们创建了商品的 controller，一个 `Product` model，应用了一个迁移来创建相应的 `products` 表和一堆 views。现在就该去用 action 来组织上述所有内容了。

### 查看商品列表

只用三条命令，我们就能创建一个应用和一个数据库（如果你使用其他数据库，那就是向一个已存在的数据库中创建一个新的表）。在我们过分担心屏幕后发生了什么事之前，先试试运行一下我们崭新登场的应用。

首先，我们开启 Rails 提供的本地服务器（如果你使用虚拟机进行开发，那必须使用 `bin/rails server -b 0.0.0.0`）：

```shell
depot> bin/rails server
=> Booting Puma
=> Rails 6.0.0 application starting in development
=> Run `rails server -help` for more startup options
Puma starting in single mode...
* Version 3.12.1 (ruby 2.6.2-p47), codename: Llamas in Pajamas
* Min threads: 5, max threads: 5
* Environment: development
* Listening on tcp://localhost:3000
Use Ctrl-C to sto
```

和我们在 demo 应用中做的一样，这条命令在我们本机的 3000 端口启动了一个 web 服务器。如果当你运行服务时出现 **Address already in use** 错误，这意味着你已经有了一个正在运行的 Rails 服务。如果你是跟着书中的示例一直做到现在，那你应该能看到我们在第四章做好的 Hello, World! 应用。你可以找到这个应用的控制台，然后使用 `Ctrl+C` 关闭它的服务。如果你是 Windows 用户，你应该会看到终端出现提示 `Terminate batch job (Y/N)?`。 如果出现了，直接输入 `y` 就可以。

现在去访问新建的应用。注意，我们在浏览器输入地址 `http://localhost:3000/products`，这个 URL 包含了端口号（3000）和 controller 名的小写形式（products）两部分。这时我们的应用是下图的样子：

![](./images/6/6-1.png)

这页面还很无聊。它展示了一个关于商品的列表，但它现在还是空的。让我们加一点数据。点击 New Product 链接，应该会出现一个表单，如下图所示：

![](images/6/6-2.png)

这些表单是一些简单的 HTML 模版，就像我们在 *Hello, Rails! on Page24* 中做的那样。事实上，我们可以修改那些代码。让我们修改一下 Description 区域的行列数量：

```erb
<%# app/views/products/_form.html.erb %>
<%= form_with(model: product) do |form| %>
  <% if product.errors.any? %>
    <div id="error_explanation">
      <h2><%= pluralize(product.errors.count, "error") %> prohibited this product from being saved:</h2>

      <ul>
        <% product.errors.each do |error| %>
          <li><%= error.full_message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <div class="field">
    <%= form.label :title %>
    <%= form.text_field :title %>
  </div>

  <div class="field">
    <%= form.label :description %>
    <%= form.text_area :description, rows: 10, cols: 60 %>
  </div>

  <div class="field">
    <%= form.label :image_url %>
    <%= form.text_field :image_url %>
  </div>

  <div class="field">
    <%= form.label :price %>
    <%= form.text_field :price %>
  </div>

  <div class="actions">
    <%= form.submit %>
  </div>
<% end %>
```

我们会在 *第8章 Task C: Catalog Display, on Page 103* 揭示更多这方面的内容。而现在，我们只是简单调整一下一个区域。让我们在其中填满内容，如下图所示（注意我们在 Description 中使用了 HTML 标签——这是有意为之并且马上就能看到效果）：

![](./images/6/6-3.png)

点击创建按钮，然后你可以看到这条新商品被成功创建。如果你这时点击 Back 链接，你应该就能看到列表中出现了新商品，如下图所示：

![](./images/6/6-4.png)

这个界面现在虽然还很丑，但它可以工作了，而且也完美的展示了所有信息。客户还可以玩一下其他链接（查看细节，编辑已存在的商品等等）。我们会向客户解释这只是第一步——这很难开口，但我们想要尽早获取她的反馈。（截止到现在我们在终端里执行了四条命令，任何人的书都会先教这四条命令。）

在这一点上，这四条命令已经为我们建立了很多东西。在继续进行下一步工作之前，再尝试多运行一条命令吧：

```shell
bin/rails test
```

这条命令的输出应该包括一行 `0 failures, 0 errors`。这个测试是由 Rails 的 scaffold 自动生成，对 model 和 controller 进行测试。这些测试目前是最小覆盖，但是他们的存在并且使你的代码如此简单的通过测试，无疑给了你自信。随着你在第二部分的持续学习，我们建议你频繁的使用这条命令。因为这会帮助你定位和追踪错误。我们会在 *迭代 B2： Models 的单元测试 on page91*。

注意如果你用的数据库不是 SQLite3，那么这一步可能会失败。到时可以检查下 *database.yml* 文件。

## 迭代 A2：做一个更漂亮的表格

我们的客户又有一个需求了（他们总是会多有一个需求）。用来展示所有商品的列表很丑，能不能让它变得更好看一点？而且既然已经做出详情了，那么能不能用商品图像的 URL 来展示图片？

我们现在面临困境了。对于开发者来说，我们被要求在呼吸之间就能快速响应这些需求，然后貌似懂得的点点头，咕哝着说：“你到底想要什么？”同时，我们也喜欢炫耀一下。最后，使用 Rails 来做这些需求开发是容易且令人愉快的，接下来让我们启动自己惯用的编辑器。

不过，在我们走得太远之前，如果能有一组一致的测试数据集来使用才好。我们 *可以* 直接使用由 scaffold 生成的界面并且从浏览器输入数据。但如果我们这么做了，未来的开发者在接手这个代码库的时候也会这么做。如果我们的项目是团队开发，团队中的每一个成员都会输入他们自己的数据。我们需要一种更好更可控的方式加载数据。来看看我们可以怎么做。Rails 有能力载入种子数据。

一开始，我们可以简单修改 *db* 文件夹下的 *seeds.rb* 文件。

然后在 `products` 表中添加一些代码。这里使用了 `Product` model 的 `create!()` 函数。接下来的内容是从上面的文件中提取出来的。如果你不想手动输入这些数据，也可以从网站[下载](https://media.pragprog.com/titles/rails6/code/rails6/depot_a/db/seeds.rb)示例代码。既然你已经到这，顺便把 *app/assets/images* 文件夹下的[图片](https://media.pragprog.com/titles/rails6/code/rails6/depot_a/app/assets/images/)也复制到你的应用中。不过请注意，*seeds.rb* 脚本会在加载新数据之前移除 `products` 表已存在的数据。如果你刚花了几个小时在应用里手动输入了不少数据，你可能不想运行这个脚本！

```ruby
# db/seeds.rb
#---
# Excerpted from "Agile Web Development with Rails 6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/rails6 for more book information.
#---
# encoding: utf-8

Product.delete_all
Product.create!(title: 'Docker for Rails Developers',
                description:
                  %{<p>
      <em>Build, Ship, and Run Your Applications Everywhere</em>
      Docker does for DevOps what Rails did for web development—it gives you
      a new set of superpowers. Gone are “works on my machine” woes and lengthy
      setup tasks, replaced instead by a simple, consistent, Docker-based
      development environment that will have your team up and running in seconds.
      Gain hands-on, real-world experience with a tool that’s rapidly becoming
      fundamental to software development. Go from zero all the way to production
      as Docker transforms the massive leap of deploying your app in the cloud
      into a baby step.
      </p>},
                image_url: 'ridocker.jpg',
                price: 38.00)
# . . .
Product.create!(title: 'Build Chatbot Interactions',
                description:
                  %{<p>
      <em>Responsive, Intuitive Interfaces with Ruby</em>
      The next step in the evolution of user interfaces is here.
      Chatbots let your users interact with your service in their
      own natural language. Use free and open source tools along
      with Ruby to build creative, useful, and unexpected interactions
      for users. Take advantage of the Lita framework’s step-by-step
      implementation strategy to simplify bot development and testing.
      From novices to experts, chatbots are an area in which everyone
      can participate. Exercise your creativity by creating chatbot
      skills for communicating, information, and fun.
      </p>},
                image_url: 'dpchat.jpg',
                price: 20.00)
# . . .

Product.create!(title: 'Programming Crystal',
                description:
                  %{<p>
      <em>Create High-Performance, Safe, Concurrent Apps</em>
      Crystal is for Ruby programmers who want more performance or for
      developers who enjoy working in a high-level scripting environment. Crystal
      combines native execution speed and concurrency with Ruby-like syntax, so
      you will feel right at home. This book, the first available on Crystal,
      shows you how to write applications that have the beauty and elegance of a
      modern language, combined with the power of types and modern concurrency
      tooling. Now you can write beautiful code that runs faster, scales better,
      and is a breeze to deploy.
      </p>},
                image_url: 'crystal.jpg',
                price: 40.00)

```

（注意在这段代码中使用了 `%{...}`。这是一个使用双引号字符串字面量的可选语法，在使用长字符串时非常方便。另外注意这里使用了 Rails 的`create!()` 函数，这个函数会因验证错误导致的无法插入数据而抛出异常。）

运行下面命令，使用测试数据填充 `products` 表：

```shell
depot> bin/rails db:seed
```

现在可以整理一下商品列表了。我们需要做三部分工作：定义一个样式规则的集合；把这些样式通过 HTML `class` 属性连接到到页面上；最后修改 HTML 使页面展示样式。

我们需要一些地方来放置样式定义。Rails 已经约定好了一个地方来放置，并且上一节运行过的 `generate scaffold` 命令已经做好了所有幕后工作。所以，我们可以直接在 *app/assets/stylesheets* 文件夹下的 *products.scss* 空样式表中加入样式。

```scss
// app/assets/stylesheets/products.scss
// Place all the styles related to the Products controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: https://sass-lang.com/
.products {
  margin: 0;
  padding: 0.5em;
  a {
    padding: 0.354em 0.5em;
    border-radius: 0.354em;
  }
  table {
    border-collapse: collapse;
  }
  td {
    padding: 0.5em;
    margin: 0;
  }

  tr.list_line_odd {
    background-color: #effeef;
  }

  td.image {
    // Hide this on mobile devices
    display: none;

    // Assume anything bigger than 30em
    // is a non-mobile device and can 
    // fit the image.
    @media (min-width: 30em) {
      display: block;
      img {
        height: 11.3em;
      }
    }
  }

  td.description {
    h1 {
      font-size: 1.4em;
    }
  }

  td.actions {
    ul {
      padding: 0;
      list-style: none;
      li {
        padding: 0.5em 0.5em;
      }
    }
  }

  tfoot {
    td {
      padding: 0.5em 0;
    }
  }
}
```

如果你选择下载这个文件，请确保文件的时间戳已经被更新。如果时间戳还未更新，那么 Rails 会在下次重启服务后才应用变化。你可以通过用编辑器打开文件并保存的方式更新时间戳。在 MacOS 和 Linux 系统中可以使用 `touch` 命令来更新时间戳。

再仔细看一下这个样式表，你可以看到它的样式规则是嵌套的，`li` 的样式规则定义在 `ul` 规则的 *内部*，而 `ul` 自己则被定义在 `td.actions` *内部*。这可以让样式规则尽可能少的重复，因此可以更容易的读，写，理解和维护。

这种嵌套规则与以 `.erb` 结尾的文件类似，而这类文件嵌套了 Ruby 的表达式和语法。如果你注意到了这个文件的结尾 `.scss`，你可能会猜这个文件被预处理成更高级的 CSS 语法，而最终被解析成 CSS。恭喜你猜对了！

再次重复一遍，就像 ERB 文件，SCSS 文件并不会干扰你写 CSS。它所做的只是提供了一种附加语法，能让开发者更容易编写和维护。所有的 SCSS 代码最终都被转换为浏览器可解析的基础 CSS。你可以在 [SCSS 官网](http://sass-lang.com/)找到更多相关内容。

最后，我们要通过一个具有 `products` 类名的元素来应用这个样式表。如果你再回头看一开始被创建的 `.html.erb` 文件，你不看不到任何样式表的引用。你甚至找不到通常用来引入资源的 HTML `<head>` 标签。相反，Rails 为整个应用维护了一个用来创建标准页面环境的单独的文件。这个文件是 *application.html.erb*，属于 Rails 布局的一部分，所以在 *layouts* 文件夹下：

```erb
<%# app/views/layouts/application.html.erb %>
<!DOCTYPE html>
<html>
	<head>
		<title>Depot</title>
		<meta name="viewport" content="width=device-width,initial-scale=1">
		<%= csrf_meta_tags %>
		<%= csp_meta_tag %>

		<%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
		<%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>
	</head>

	<body>
		<main class='<%= controller.controller_name %>'>
			<%= yield %>
		</main>
	</body>
</html>
```

你会注意到我们已经用具有当前 controller 名类的 `<main>` 标签包裹了内容。这意味着当我们渲染一个商品列表时，这个列表会使用 CSS `products` 类名，而当我们渲染一个订单时，会使用 `orders` 类名。通过这种方式标记我们的 CSS 样式，然后无论如何 Rails 都会把 *app/assets/stylesheets* 下的所有样式应用到每一个页面。如果我们只想要把样式应用到订单页面的一张表头上，我们可以写 `.orders th { <<css>> }` ——即使 CSS 也会被非订单页面引入——但它并不会生效，因为非订单页面没有具有 `orders` 类的上级元素。

现在我们有了样式表，样式会应用到表级的模板组件，接下来就该编辑 *app/views/products* 目录下的 *index.html.erb* 文件，把 scaffold 生成的默认代码替换：

```erb
<%# app/views/products/index.html.erb %>
<% if notice %>
  <aside id="notice"><%= notice %></aside>
<% end %>

<h1>Products</h1>

<table>
  <tfoot>
    <tr>
      <td colspan="3">
        <%= link_to 'New Product', new_product_path %>
      </td>
    </tr>
  </tfoot>
  <tbody>
    <% @products.each do |product| %>
      <tr class="<%= cycle('list_line_odd', 'list_line_even') %>">

        <td class="image">
          <%= image_tag(product.image_url, class: 'list_image') %>
        </td>

        <td class="description">
          <h1><%= product.title %></h1>
          <p>
            <%= truncate(strip_tags(product.description),
                         length: 80) %>
          </p>
        </td>

        <td class="actions">
          <ul>
            <li><%= link_to 'Show', product %></li>
            <li><%= link_to 'Edit', edit_product_path(product) %></li>
            <li>
              <%= link_to 'Destroy',
                           product, 
                          method: :delete,
                          data: { confirm: 'Are you sure?' } %>
            </li>
          </ul>
        </td>
      </tr>
    <% end %>
  </tbody>
</table>
```

这个模板使用了许多嵌入 Rails 的特性：

  - 列表中的每一行都有可选的背景颜色。Rails 通过调用 helper 函数为每一行动态设置 `list_line_even` 或 `list_line_odd` 的 CSS 类，通过类自动切换两种不同的样式。

  - `truncate()` helper 被用来展示商品描述的前八十个字符。但是在调用 `truncate()` 之前，还调用了 `strip_tags()` 来移除商品描述中的 HTML 标签。
  
  - 注意 `link_to 'Destroy'` 这行。看看它是怎么使用参数 `data: { confirm: 'Are you sure?' }`。如果你点击这个链接，Rails 会安排浏览器弹出一个弹窗，让你在执行这条链接并且删除这条商品之前确认你的操作。（而且，在 *sidebar on page83* 中你可以看到它的内部机制。）

我们在数据库中载入了一些测试数据；重写了用来展示商品列表的 *index.html.erb* 文件；在 *products.scss* 中写上了自己的样式表；然后通过 *application.html.erb* 的布局文件把这个样式表加载到我们页面。现在我们可以在浏览器中访问 [http://localhost:3000/products](http://localhost:3000/products)。最终商品列表的展示效果如下截图：

![](./images/6/6-5.png)

好了，我们自豪的把客户要求的新商品列表展示给她看了，而且她很高兴。现在是时候创建店面了。

### 我们刚刚做了什么

在这一章里，我们为商城应用做好了幕后准备：

  - 我们创建了一个开发数据库。
  - 我们使用一个 迁移 来创建并修改我们开发服务器的 schema。
  - 我们创建了 `products` 表然后使用 scaffold 生成器把表写到应用中并且维护它。
  - 我们更新了一个应用级的布局，并且控制特定 view 用来展示商品列表。

我们刚刚所做的事情并不难，而且还可以让我们快速上手。对应用来说数据库非常重要，但是不用害怕。事实上，大部分的开发中我们可以最后再选择数据库，只使用 Rails 默认提供的东西来开始开发。

在这个应用中，更重要的是要让 model 正确工作。正如你所见，哪怕是这个小应用，一开始做 model 中变量的数据类型的选择时，并不能完全掌握这些变量的本质，所以有问题的地方可以稍后处理。

> `method::delete` 相关的信息
> 
> 你可能已经注意到 scaffold 生成的 Destroy 链接包含一个 `method::delete` 参数。这个参数决定了 `ProductsController` 类调用哪个方法，同时也影响着 HTTP 方法的使用。
> 
> 浏览器使用 HTTP 请求与服务通信。HTTP 定义了一个动词集合，浏览器定义了在不同场景使用这些请求。比如，一个规范的超链接，会使用 `GET` 请求。`GET` 请求被 HTTP 定义为获取数据的手段因此不支持任何副作用。以这种方式使用 `method` 参数指定这条超链接为 HTTP `DELETE` 请求。Rails 根据 `method` 信息来决定请求被路由到哪一个 controller 里的哪一个 action。
> 
> 要注意的是，在浏览器里面这么用的时候，Rails 会把 HTTP `POST` 请求替换为 `PUT`, `PATCH` 和 `DELETE` 请求。在这个过程中会附加一个额外参数，以便在页面路由时可以回到请求的初始地址。无论如何，请求不会被网络爬虫缓存或触发。

### 自习天地

接下来的东西你可以自己试一下：

  - 我们在数据库中使用一个 migration 创建了一个表。试试使用 `bin/rails dbconsole` 检查一下我们的表。这条命令会让你最直观的看到 app 使用的 SQLite 数据库。输入 `.help` 然后敲下回车键，你就能看到命令行中执行测试的数据库。如果你了解 SQL，你也可以直接执行 SQL 语句。
  - 如果你还有时间，你可以把代码版本回滚到 migration 之前。然后敲下命令：`depot> bin/rails db:rollback`。

    你的 schema 会被立刻回滚，`products` 表将会消失。再次执行 `bin/rails db:migrate` 将会重新创建表。同时你也希望能重新加载种子数据。你可以在 *Chapter 22, Migrations, on page 413* 中找到更多信息。
  - 我们之前提到过版本管理，而现在又是保存我们所做工作的一个很好的时机。本书极度推荐使用 Git 来进行版本管理，在首次使用前需要进行一些微小的配置；最基础的配置就是先提供你的名字和邮箱：

    ```shell
    depot> git config --global --add user.name "Sam Ruby"
    depot> git config --global --add user.email rubys@intertwingly.
    ```
    
    你也可以通过下面的命令确认配置：

    ```shell
    depot> git config --global --list
    ```

    Rails 也提供了一个 *.gitignore* 文件，这个文件用来告知 Git 不需要被版本管理的文件：

    ```shell
    # Ignore bundler config.
    /.bundle
    
    # Ignore the default SQLite database.
    /db/*.sqlite3
    /db/*.sqlite3-journal
    /db/*.sqlite3-*

    # Ignore all logfiles and tempfiles.
    /log/*
    /tmp/*
    !/log/.keep
    !/tmp/.keep

    # Ignore uploaded files in development.
    /storage/*
    !/storage/.keep
    /public/assets
    .byebug_history

    # Ignore master key for decrypting credentials and more.
    /config/master.key
    /public/packs
    /public/packs-test
    /node_modules
    /yarn-error.log
    yarn-debug.log*
    .yarn-integrit
    ```

    需要注意的是这个文件名是以一个 `.` 开头，基于 Unix 操作系统可以使用 `ls -a` 查看到该文件。

    不过目前，我们已经做完了全部配置。剩下的任务是添加所有的改动文件，然后使用一条提交信息来提交这些改动（注意 Rails 在初始化项目的时候就已经执行了 `git init`）：

    ```shell
    depot> git add .
    depot> git commit -m "Depot Scaffold"
    ```

    两条命令完成版本管理的全部配置可能不是很令人激动，但这意味着你不用再反复试验了。如果你失误覆盖或删除了一个文件，你也可以使用下面的命令回到错误发生前的那一点：

    ```shell
    depot> git checkout .
    ```

