让我们写一个简单的应用，作为验证我们个人电脑上已经安装好 rails 的标准。通过这种方式，让我们对如何使用 rails 进行开发工作初窥门径。

## 创造一个新应用

安装 Rails 框架时会自动帮你安装一个命令行工具 `rails`，可以用这个工具来编写你的每一个 Rails 应用。

为什么要先用这个单独的命令行工具？而不是直接用最顺手的 IDE 从头开始创建源代码？如果你想这么做当然可以，毕竟 Rails 应用也是由 Ruby 语言写的。但是 Rails 框架实现了许多黑盒功能，让你只用简单几行配置就能成功运行 Rails 应用。这些黑盒功能的运行依赖于 Rails 能遍历所有各类组件，你在不久之后就能看到(in *Where Things GO, on Page 309*)。这意味着必须创建一个特定的目录结构，而我们书写的代码只能插入到合适的目录里面。rails 命令可以帮助我们创建好一个特定的目录结构，并且用 rails 标准代码填充好示例。

要创建你的 Rails 应用首先打开一个 Terminal，然后进入到想要初始化 Rails 项目的目标文件夹。在本书的例子中，把创建 Rails 项目的目标文件夹命名为 *work*；在 *work* 中使用 `rails` 命令创建的应用，我们把它命名为 *demo*。请注意，如果 *work* 文件夹中已经含有一个名叫 *demo* 的文件或文件夹，`rails` 命令初始化的 *demo* 项目将会覆盖你原先的文件。(注意：如果你想使用指定版本的 rails，如书中 *Choosing a Rails Version, on Page 14* 所写的那样，那现在就是更改的机会。)

```shell
rubys> cd work
work> rails new demo

...

work>
```

以上命令会生成一个 *demo* 文件，进入该文件并且使用命令展示全部内容试试。

```shell
work> cd demo
demo> ls -p
app/ db/ node_modules/ README.md yarn.lock
babel.config.js Gemfile package.json storage/
bin/ Gemfile.lock postcss.config.js test/
config/ lib/ public/ tmp/
config.ru log/ Rakefile vendor/
```

这么多文件或文件夹，在一开始一定会吓人一跳，但是目前你可以忽略其中的大部分。本章中，我们只会直接使用其中两个：*bin* 目录放置 Rails 的可执行文件；*app* 目录用来写我们自己的代码。

如何检查你的 Rails 项目的详细情况：

```shell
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

```shell
demo> bundle exec rails about
```

等到 `bin/rails about` 运行成功，你就有开始一个独立运行的网页服务器需要的一切，然后就可以运行新建的 Rails 应用。好了，不扯远了，直接开始运行 demo 应用。

```shell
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

```shell
demo> bin/rails server -b 0.0.0.0
```

正如运行后的第二行（从下向上）跟踪信息，我们运行起来的 web 服务器跑在 3000 端口。localhost 地址意思是 Puma web 服务器只接受源自本机地址的请求。我们可以通过浏览器访问 [http://localhost:3000](http://localhost:3000)，结果如下图显示。

![](images/2/2-1.jpg)

回到控制台窗口（以下称终端），你可以看到打开 Rails 应用后的追踪日志，服务端就这么运行在这个终端中。之后，随着我们码写应用的代码，并且在浏览器中运行，就能继续在这个终端里面看到浏览器输入请求的追踪日志。当需要关闭应用的时候，可以在终端中键入 `Ctrl + C` 来停止服务（现在先别这么做——我们马上就要用到这个应用了）。

如果你想要这个服务被和你处于同局域网内的其他电脑访问，有两种方式可以实现：
  1. 分别列出其他机器允许访问服务列表
  2. 允许每一个人都可以访问你的开发服务器，只需要在 *config/environments/development.rb* 文件中添加一行
   
      `config.hosts.clear`

同时你也要指定 `0.0.0.0` 作为主机，通过以下代码实现：

```shell
demo> bin/rails server -b 0.0.0.0
```

在本小结，我们成功运行起来了一个新应用，但是我们还没有码写自己的代码，别急，我们接下来就搞！
