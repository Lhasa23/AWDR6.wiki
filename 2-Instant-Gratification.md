让我们写一个简单的应用，用于验证我们的电脑上是否已经安装好 rails。通过这种方式，我们会对如何使用 rails 进行开发初窥门径。

## 创造一个新应用

安装 Rails 框架的同时会自动安装一个命令行工具 `rails`，这个工具可以用来编写你的每一个 Rails 应用。

为什么要先用这个单独的命令行工具，而不是直接用最顺手的 IDE 从头开始创建源代码？如果你想这么做当然可以，毕竟 Rails 应用也是由 Ruby 语言写的。但是 Rails 框架实现了许多黑盒功能，让你只用简单几行配置就能成功运行 Rails 应用。这些黑盒功能的运行依赖于 Rails 能遍历所有组件，你在不久之后就能看到(in *Where Things GO, on Page 309*)。这意味着必须创建一个特定的目录结构，而我们书写的代码只能插入到相应的目录中。rails 命令不但可以帮助我们创建好一个特定的目录结构，而且会在目录里面预设好示例代码。

要创建你的 Rails 应用，首先打开一个 Terminal，然后进入到想要初始化 Rails 项目的目标文件夹。在本书的例子中，把创建 Rails 项目的目标文件夹命名为 *work*；在 *work* 中使用 `rails` 命令创建的应用，我们把它命名为 *demo*。请注意，如果 *work* 文件夹中已经含有一个名叫 *demo* 的文件或文件夹，`rails` 命令初始化的 *demo* 项目将会覆盖你原先的文件。(注意：如果你想使用指定版本的 rails，如书中 *Choosing a Rails Version, on Page 14* 所写的那样，那现在就是更改的机会。)

```bash
rubys> cd work
work> rails new demo

...

work>
```

以上命令会生成一个 *demo* 文件，进入该文件并且使用命令展示全部内容试试。

```bash
work> cd demo
demo> ls -p
app/ db/ node_modules/ README.md yarn.lock
babel.config.js Gemfile package.json storage/
bin/ Gemfile.lock postcss.config.js test/
config/ lib/ public/ tmp/
config.ru log/ Rakefile vendor/
```

这么多文件或文件夹，在一开始一定会吓人一跳，但是目前你可以忽略其中的大部分。本章中，我们只会直接使用其中两个：*bin* 目录放置 Rails 的可执行文件；*app* 目录用来写我们自己的代码。

按以下方式检查你的 Rails 项目的详细情况：

```bash
# Unix
demo> bin/rails about

# Window
demo> ruby bin\rails about
```

如果你获取到的 Rails 版本不是 6.0.1，可以重读 *Choosing a Rails Version, on Page 14*。

这个命令也可以检测通用安装错误。例如：如果安装完成后没发现 JavaScript 运行时，这个命令将提供你一个可用的运行时链接。

从 `bin/` 这个前缀就能看出来，以这个前缀开始的命令都是运行 *bin* 目录下的 `rails` 命令。这个命令是 Rails 可执行文件的封装。这么做有两个目的：确保你运行的所有依赖都是正确的版本；通过预载应用加速你 Rails 命令的初启动时间。

如果你看到了一大堆关于已经初始化的常量的信息，或者可能是一个拓展插件的冲突，可以考虑删掉 *demo* 目录，使用 `RVM gemsets` 创建一个分离的 `rails` 版本环境，然后从头开始重做一遍。

如果 `bin/rails about` 运行出错，那就试试用 `bundle exec` 运行 `rails` 命令：

```bash
demo> bundle exec rails about
```

等到 `bin/rails about` 运行成功，你就有开始一个独立运行的网页服务器需要的一切，然后就可以运行新建的 Rails 应用。好了，不扯远了，直接开始运行 demo 应用。

```bash
demo> bin/rails server
=> Booting Puma
=> Rails 6.0.1 application starting in development
=> Run `rails server --help` for more start up options
Puma starting in single mode ...
* Version 3.12.1 (ruby 2.6.2 - p47), code name:Llamas in Pajamas
* Min threads: 5, max threads: 5
* Environment: development
* Listeningon tcp://localhost:3000
Use Ctrl-C to stop
```

如果你在虚拟机上运行项目，你就需要以下命令：

```bash
demo> bin/rails server -b 0.0.0.0
```

正如运行后的第二行（从下向上）追踪日志所示，我们的 web 服务器运行在 3000 端口。localhost 地址意思是 Puma web 服务器只接受源自本机地址的请求。此时我们可以通过浏览器访问 [http://localhost:3000](http://localhost:3000)，结果如下图显示。

![](images/2/2-1.jpg)

回到控制台窗口（以下称终端），你可以看到打开 Rails 应用后的追踪日志，Rails 应用已经开始正常的工作。之后，随着我们不断添加应用代码，然后在浏览器中运行，就能继续在终端里看到浏览器请求的追踪日志。当需要关闭应用时，可以在终端中键入 `Ctrl + C` 来停止服务（现在先别这么做——因为我们稍后就要用到这个应用）。

如果你想要这个服务被和你处于同一局域网内的其他电脑访问，可通过以下两种方式实现：
  1. 分别列出其他机器允许访问的服务列表
  2. 允许每一个人都可以访问你的开发环境服务器，只需要在 *config/environments/development.rb* 文件中添加如下代码

      `config.hosts.clear`

同时你也要指定 `0.0.0.0` 作为主机，通过以下代码实现：

```bash
demo> bin/rails server -b 0.0.0.0
```

在本节中，我们成功运行起来了一个新应用，但是我们还没有编写自己的代码，别急，我们接下来就进行码写！

## Hello Rails!

按照惯例——学习一个新系统或新语言时的第一行代码都是输出一句 `Hello World!`。接下来我们将要创造 Rails 中这令人愉悦的欢迎仪式。做完这件事，再继续润色刚刚创建的新系统。

在后面的章节 (*Chapter 3, The Architecture of Rails Applications, on Page 37*) 你将了解到 Rails 是一个 MVC 框架。Rails 接受浏览器端发送的请求，对请求进行解析并找到对应的 controller，然后在这个 controller 中调用对应的 action。接下来这个 controller 会激活一个特定的 view 给用户展示最终结果。好消息是 Rails 封装好了绝大部分链接到 action 的通信机制。我们的 Hello World! 应用需要编写一个 controller 和一个 view，然后需要一个路由来接通这两部分。这时候还不需要 Model，因为截至目前还没有需要处理的数据。接下来先开始写 controller 的部分。

就和我们开始用 `rails` 命令创建一个新的 Rails 应用一样的方式，用 `rails generate` 命令为我们的项目创建一个新的 controller。现在，来创建一个名叫 `say` 的 controller：首先确保目前路径在 *demo/* 目录下然后运行命令；`rails generate` 命令（第一个参数为 `controller`）第二个参数传入 controller 的名字；后面的参数传入你想让这个 controller 支持的 action：

```bash
demo> bin/rails generate controller Say hello goodbye
Running via Spring preloader in process 2503
  create app/controllers/say_controller.rb
   route get 'say/hello'
  get 'say/goodbye'
    invoke erb
    create app/views/say
    create app/views/say/hello.html.erb
    create app/views/say/goodbye.html.erb
    invoke test_unitcreatetest/controllers/say_controller_test.rb
    invoke helpercreateapp/helpers/say_helper.rb
    invoke test_unit
    invoke assets
    invoke scss
    create app/assets/stylesheets/say.scss
```

`rails generate` 命令执行中会打印出创建过程中生成的文件和目录，需要注意一下这些文件和目录添加到我们项目中的时间点。我们暂时只需要关注这些文件中的一个脚本和 `.html.erb` 文件。

我们要查看的第一个源文件就是 controller。你可以在 *app/controllers/say_controller.rb* 文件中找到这个 controller。让我们简单看一下：

```ruby
class SayController < ApplicationController
  def hello
  end

  def goodbye
  end
end
```

很便捷是吧？`SayController` 是一个继承自 `ApplicationController` 的类，它因此天然具备 controller 的所有默认行为。那这段代码有什么用？现在它还起不到任何作用——我们只是简单的创建了两个名字分别是 `hello()` 和 `goodbye()` 的空 action 方法。想要理解为什么方法名要遵守这样的命名规范，就需要进一步了解 Rails 如何处理请求。

### Rails and Request URLs

像其他所有 web 应用一样，Rails 应用提供给用户的操作也是与 URL 相关的。当你在浏览器中输入 URL，你就是在跟应用代码进行沟通，然后应用代码会对你的请求生成一个响应。

现在让我们试试。在浏览器中导航到网址 [http://localhost:3000/say/hello](http://localhost:3000/say/hello) 你能看到以下截图。

![](images/2/2-2.png)

### Our First Action

到现在为止，我们不仅已经能把 URL 与 controller 联通，而且 Rails 已经指明了接下来要做什么——即告诉 Rails 要展示什么。这是 views 的入口。还记得之前用命令生成新 controller 的时候，命令自动在我们的应用里新增了几个文件和一个目录么？这个目录里面包含了 controller 中 views 的模板文件。在示例中，我们给 controller 命名为 `say`，因此 views 会在 *app/views/say* 目录下。

在默认情况下，Rails 会自动在文件中寻找与它处理的 action 同名的模板。在我们的例子中，这意味着 Rails 会自动找到 *app/views/say* 路径下文件名为 *hello.html.erb* 的文件（为什么是 `html.erb`？稍后就给你解释。）。现在，我们在这个文件中编写一点基本的 HTML 代码。

```html
<h1>Hello From Rails!</h1>
```

保存 *hello.html.erb* 文件，然后刷新浏览器。你能看到刚刚代码对应的欢迎界面，如下图所示：

![](./images/2/2-3.png)

到现在为止，我们研究了 Rails 应用中的两个文件：看了看 controller 的实现；修改了浏览器展示页面的一个模板文件。

这些文件都按 Rails 规则放置：controller 放在 *app/controllers* 目录下，views 放在 *app/views* 目录下。如下结构图：

![](./images/2/2-4.png)

### 做一个动态页面

到目前为止，我们的 Rails 应用程序还很无聊——它只展示一个静态页面。接下来加入动态数据，让它每次展示页面时显示当前时间。

首先我们要修改 view 模板文件——现在它需要一个时间作为字符串展示。不过这带来了两个问题，一：我们如何把动态内容加到模板里？二：从哪里获取当前时间？

#### 动态内容

Rails 提供了多种方式供你生成动态模板。最常用的方法，也是我们即将教给你的方法，就是在模板文件中嵌入 Ruby 代码。这也是为什么模板文件名字是 *hello.html.erb*；*.html.erb* 后缀回告知 Rails 使用 ERB 系统来拓展文件内容。

ERB 是一个过滤器，可以处理 *.erb* 文件并且输出一个转译后的版本，它在安装 Rails 过程中预置安装。在 Rails 中转译后的文件通常是 HTML 文件，但它还可以转译成其它类型的文件。转译过程中，常规内容不会有任何变动只是原样输出。然而被包在 `<%=   %>` 之间的内容被当作 Ruby 代码执行。执行后的结果转成 string 型数据，插入到原先 `<%=   %>` 表达式的地方。例如：改写 *hello.html.erb* 使其展示当前时间：

```erb
<h1>Hello from Rails!</h1>
<p>
  It is now <%= Time.now %>
</p>
```

再次刷新页面，就可以看到页面展示 Ruby 标准格式的当前时间。如下图所示：

![](./images/2/2-5.png)

你会注意到每次刷新页面的时候时间也会相应的改变，就像我们真的生成了一个动态内容一样。

> 让开发更简单
>
> 你可能会注意到我们到目前为止的所有开发中，当编写代码之后，不需要手动重启应用。应用一直在终端里面不断更新。而我们的每次代码更新都能在运行应用的浏览器中看到。这是怎么做到的？
>
> 因为 Rails 分发器十分智能。在开发环境 development 下（与测试环境 testting 和生产环境 production 相对），浏览器产生新请求的时候 Rails 会自动重载源文件。这就是说，在我们编辑了 Rails 应用代码之后，分发器会确保运行的是最新的代码。这对开发非常友好。
>
> 然而，这种灵活性是有代价的：输入 URL 之后会有一个短暂的停顿，直到应用响应。这是因为分发器在重载内容。在开发环境下这是一个值得付出的代价，但在生产环境中是难以接受的。因此，在生产部署中会禁用热更新。

#### 添加一个时间

最初的问题是在我们的应用中展示时间。现在我们知道了如何使应用展示动态数据。接下来的第二个问题是从哪里获取时间。

我们已经做到了在 *hello.html.erb* 模板文件中嵌入一条 Ruby 的 `Time.now()` 调用。每一次访问页面，用户都能在页面中看到当前时间。这对一个小应用来说可能已经足够。但是通常来说，我们都想要做一点与众不同的东西。现在，我们把展示时间的逻辑的定义放到 controller 里面，然后让 view 只用于显示。改变一下 controller 里面的 action 方法，向一个名为 `@time` 的实例变量中设置时间值：

```ruby
class SayController < ApplicationController
  def hello
    @time = Time.now
  end
  def goodbye
  end
end
```

在 *.html.erb* 模版中，我们使用这个实例变量，把时间值发布到输出中：

```erb
<h1>Hello from Rails!</h1>
<p>
  It is now <%= @time %>
</p>
```

当我们刷新浏览器，又可以看到当前时间了，说明 controller 和 view 之间成功完成了通信。

我们为什么自找麻烦会先在 controller 里面设置时间然后在 view 中使用？问得好。在本应用中，这样的行为确实没有什么收益，但是把业务逻辑放在 controller 层会对未来的开发更有益处。例如，我们以后要扩展本应用以交付多国的使用者使用。这样一来，我们就要确定使用者所在位置，提供一个符合使用者时区的标准时间。这需要大量的应用级别的代码，就不适合把它放到 view 层。通过在 controller 层设置时间，我们的应用就可以更灵活：我们可以在 controller 中改变时区，而不用在 view 层改变任何代码。这里的时间是一个*数据*，应该由 controller 提供给 view。我们可以在未来介绍 model 时看到更多相关的约定。

### 迄今为止的故事

让我们简单回顾一下我们的应用现在是如何工作的。

1. 使用者可以通过浏览器访问应用。在我们的例子中，使用本地 URL [http://localhost:3000/say/hello](http://localhost:3000/say/hello) 访问应用。
2. 然后 Rails 会去匹配路由信息，在上面的 URL 中会把后面的路径分成两部分并解析。`say` 的部分被解析成一个 controller，因此 Rails 会据此创建一个 `SayController` 类的新实例（文件路径： *app/controllers/say_controller.rb*）。
3. 下一部分 `hello` 作为一个 action。是 Rails 将在对应 controller 中触发的一个方法。这个 action 方法创建了一个 `Time` 对象来维护当前时间，并且把它放入 `@time` 实例变量中。
4. Rails 会寻找一个模板来展示结果。它会寻找 *app/views* 目录下的与 controller 同名（`say`）的子目录，然后在这个子目录里寻找与 action 同名的 erb 文件（ *hello.html.erb*）。
5. Rails 通过 ERB 模板系统处理这个文件，执行所有嵌入式 Ruby 代码，或者分发 controller 里设置的值。
6. 结果返回给浏览器，接下来 Rails 结束这一个请求进程的处理。

这不是故事的全部。 Rails 提供了很多机会来覆盖这个基本的工作流程（我们很快就会利用它们）。就目前而言，我们的故事说明了约定大于配置，这是 Rails 哲学的基本部分之一。 Rails 应用程序是一门典型的很少或不使用外部配置的语言框架。这是因为 Rails 提供了方便的默认值，并且因为你将某些约定应用于 URL 是如何构建、controller 定义在哪个文件中，或者使用哪个类名和方法名，所以所有层级以一种自然的方式结合在一起。

## 将页面连接到一起

目前我们的 web 应用只有一个页面，这种情况并不普遍。所以让我们再为 *Hello World!* 应用添加一些炫酷的功能。

一般来说，我们的应用中每一个页面都有与之对应的独立的 view。虽然我们还需要一个新的 action 方法来处理这个新页面，但目前还是把这个新 action 写在之前的 controller 中。这并不是常见的做法，但现在还没有特别的功能需要我们新建一个 controller。

我们已经在这个 controller 里定义了一个 `goodbye` 方法，所以剩下的工作是去更新已经在 *app/views/say* 目录下生成的 goodbye scaffolding。这一次要更新的文件是 *goodbye.html.erb*，因为默认情况下模板都是按操作它的 action 来命名。

```erb
<h1>Goodbye!</h1>
<p>It was nicehavingyou here.</p>
```

再次打开浏览器，不过这次我们使用新 URL [http://localhost:3000/say/goodbye](http://localhost:3000/say/goodbye) 来访问新的页面。你就会看到像下图一样的页面。

![](images/2/2-6.png)

现在我们要连接两个页面。在 *hello* 页面放置一个可以跳转到 *goodbye* 页面的链接，反之在 goodbye 页面也同样放置一个跳转到 *hello* 页面的链接。在真实的应用中，我们可能会用一些合适的按钮来实现，但目前先用超链接来代替。

我们已经知道 Rails 按照约定把 URL 解析到一个目标 controller 和该 controller 中的一个 action。因此，一种简单的方法是在我们的链接上采用这种 URL 约定。

分别改写两个 erb 文件。

```erb
<!-- hello.html.erb -->
<p>
  Say <a href="/say/goodbye">Goodbye</a>!
</p>
```

```erb
<!-- goodbye.html.erb -->
<p>
  Say <a href="/say/hello">Hello</a>!
</p>
```

这种链接页面的方式肯定有用，但多少有点脆弱。如果我们把应用部署到服务器之后，静态的 URL 可能会失效。我们把 URL 按 Rails 的规范硬编码到我们的代码里；而 Rails 有可能在未来的版本中改变这种规范。

好消息是，我们并不需要冒这样的风险。Rails 有一堆可以被用在 view 模版中的 helper 方法。在这里，我们会用到 `link_to()` 这个 helper 方法，这个方法会创建一个指向某个 action 的超链接。（`link_to()` 还能做到更多，但现在让我们慢慢来。）使用 `lint_to()` 来改写我们的代码，*hello.html.erb* 就变成了下面这样：

```erb
<h1>Hello from Rails!</h1>
<p>
  It is now <%= @time %>
</p>
<p>
  Time to say
  <%= link_to "Goodbye", say_goodbye_path %>!
</p>
```

上面的 ERB 文件的 `<%=  %>` 代码中对 `link_to()` 进行了调用。这创建了一个会触发 `goodbye()` acion 的 URL。`link_to()` 的第一个参数是展示在超链接中的文本，第二个参数告知 Rails 生成一个指向 `goodbye()` action 的链接。

我们先停下来研究一下如何生成链接。我们写了如下代码：

```erb
link_to "Goodbye", say_goodbye_path
```

首先，`link_to()` 是一个函数调用。（在 Rails 中，我们调用 helpers 中的方法来使编写模板更容易。）如果你从 Java 这类语言转来写 Ruby，你可能会惊讶于 Ruby 不强制在参数两边加括号。当然你可以凭自己喜好加上括号。

`say_goodbye_path` 是 Rails 提供给应用 views 的一个提前计算好的值。它被计算为 */say/goodbye* 路径。随着本书内容的逐步推进，你会看到 Rails 已经为你在应用中所用到的所有路由命名。

现在回到应用。我们在浏览器中输入 *hello* 页面，就可以发现这个页面现在包含了一个跳转到 *goodbye* 页面的链接，如下截图所示：

![](images/2/2-7.png)

我们可以在 *goodbye.html.erb* 中进行相应的更改，将其链接回初始的 *hello* 页面：

```erb
<h1>Goodbye!</h1>
<p>It was nicehavingyou here.</p>
<p>
  Say <%= link_to "Hello", say_hello_path %> again.
</p>
```

到目前为止，我们做完了一些应该能发挥一些作用的事情，并且——毫不意外——它们确实起作用了。但是，真正考验一个框架对开发者友好程度的标准是出错状态下的响应。在我们还没有投入太多精力在代码的时候，正是学习调试错误的最好时机。

## 当应用出错时

本节的开始，我们先看看一个由于编辑器代码提示导致的拼写错误，如下：

```ruby
class SayController < ApplicationController
  def hello
    @time = Time.know
  end

  def goodbye
  end
end
```

此时你再在浏览器中刷新 [http://localhost:3000/say/hello](http://localhost:3000/say/hello) 页面，应该会出现如下内容。

![](images/2-8.png)

出于对安全的考虑，当在本地机器中访问 web console 时，它被配置为只能用于展示内容。如果你通过另一台机器访问 web console，你需要调整配置才能看到相应内容。如果想所有人都可以查看 web console，只需要将下面的代码加入 `config/environments/development.rb` 中，再重启服务器即可。

```ruby
config.web_console.whitelisted_ips=%w( 0.0.0.0/0::/0)
```

接着，我们仔细研究一下之前提示的错误信息（"undefined method know"），而且 Rails 还会提供一些其他信息，比如出错代码的具体位置，堆栈信息，以及请求参数等（刚才的错误中没有请求参数）。它还提供了触发展示 session 和环境相关信息的功能。

如果你运行 Ruby 2.3.0 或更高版本，甚至可以看到来自 Ruby 的建议：“Did you mean? now.” 这是种十分优质的错误提示。

在窗口的底部你会看见一个由黑色背景和白色文字组成的区域，看起来与命令行窗口十分相似。这是 Rails 的 *web console*。你可以在其中尝试来自 Ruby 的修改建议，也可以运行一些表达式。让我们亲自试试，效果如下图。

![](images/2-9.png)

总而言之，这都是一些辅助方法。

我们已经见识过代码错误产生的效果。现在，让我们看看 URL 错误时会发生什么。访问 [http://localhost:3000/say/hullo](http://localhost:3000/say/hullo)，将出现如下图一样的界面：

![](images/2-10.png)

这与之前代码错误引起的效果类似，有所不同的是错误信息中不展示源代码，而是展示一组你可能想访问的路由，以及这些路由关联的 controller 和 action。我们稍后再详细解释，现在我们先关注 Path Match 的输入框。如果你在其中输入 URL 的一部分，你将看见一组匹配的 URL。不过现在我们不需要搜索，因为我们只有两个路由，但以后我们创建大量路由时它会极其有用。

目前为止，我们已经完成了这个小打小闹的应用，在这个过程中也验证了安装后的 Rails 能够正常运行，在应用出现错误时会提供许多有用的信息。之后我们将要构建一个真正的应用。

### 小结

我们通过创建一个简易的应用学习了下列知识点：

- 创建 Rails 应用的方式及在 Rails 应用中创建 controller 的方式
- 在 controller 如何创建动态内容，并通过 view 模板展示
- 如何将几个页面关联起来
- 如何 debug 代码或 URL 中的问题

这为后面的学习打下了坚实的基础，并且它也不会耗费你过多的时间和精力。在后面的章节中我们会再次接触到这些知识点，并且利用它们创建一个更庞大的应用。

### 自习天地

下面的题目需要你自己练习：

- 试试下面的表达式：
  - `Addition: <%= 1 + 2 %>`
  - `Concatenation: <%= "cow" + "boy" %>`
  - `Time in one hour: <%= 1.hour.from_now.localtime %>`

- 下面的方式会返回当前目录下的所有文件：
  `@files = Dir.glob('*')`

  通过上述方式在 action 中赋值一个实例变量，并在相应的模板中展示文件名。
  提示：你可以通过遍历方式展示，类似正文的代码：
  ```erb
  <% @files.each do |file| %>
    file name is: <%= file %>
  <% end %>
  ```

  或许你可以用 `<ul>` 展示一列数据。

### 善后工作

如果你已经跟着本章的内容编写了一些代码，那现在本章的示例应用已经可以在你的电脑中运行。我们会从 **Chapter 6, Task A: Creating the Application** 开始继续编码工作，不过当我们再次运行应用时可能会发生冲突，因为 3000 端口已经被占用。所以我们应用先在终端按下 `Ctr-C` 将应用停下。如果是 Windows 系统的用户需要按下 `Ctrl-Pause/Break`。

下章，我们将纵览 Rails 相关的知识点。
