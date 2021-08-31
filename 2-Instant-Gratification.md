让我们写一个简单的应用，作为验证我们个人电脑上已经安装好 rails 的标准。通过这种方式，让我们对如何使用 rails 进行开发工作初窥门径。

## 创造一个新应用

安装 Rails 框架时会自动帮你安装一个命令行工具 `rails`，可以用这个工具来编写你的每一个 Rails 应用。

为什么要先用这个单独的命令行工具？而不是直接用最顺手的 IDE 从头开始创建源代码？如果你想这么做当然可以，毕竟 Rails 应用也是由 Ruby 语言写的。但是 Rails 框架实现了许多黑盒功能，让你只用简单几行配置就能成功运行 Rails 应用。这些黑盒功能的运行依赖于 Rails 能遍历所有各类组件，你在不久之后就能看到(in *Where Things GO, on Page 309*)。这意味着必须创建一个特定的目录结构，而我们书写的代码只能插入到合适的目录里面。rails 命令可以帮助我们创建好一个特定的目录结构，并且用 rails 标准代码填充好示例。

要创建你的 Rails 应用首先打开一个 Terminal，然后进入到想要初始化 Rails 项目的目标文件夹。在本书的例子中，把创建 Rails 项目的目标文件夹命名为 *work*；在 *work* 中使用 `rails` 命令创建的应用，我们把它命名为 *demo*。请注意，如果 *work* 文件夹中已经含有一个名叫 *demo* 的文件或文件夹，`rails` 命令初始化的 *demo* 项目将会覆盖你原先的文件。(注意：如果你想使用指定版本的 rails，如书中 *Choosing a Rails Version, on Page 14* 所写的那样，那现在就是更改的机会。)

```shell
rubys>cd work
work>rails new demo

...

work>
```

以上命令会生成一个 *demo* 文件，进入该文件并且使用命令展示全部内容试试。

```shell
work>cd demo
demo>ls -p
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
demo>bin/rails about

# Window
demo>ruby bin\rails about
```

如果你获取到的 Rails 版本不是 6.0.1，可以重读 *Choosing a Rails Version, on Page 14*。

这个命令也可以检测通用安装错误。例如：如果安装完成后没发现 JavaScript 运行时，这个命令将提供你一个可用的运行时链接。

从 `bin/` 这个前缀就能看出来，以这个前缀开始的命令都是运行 *bin* 目录下的 `rails` 命令。这个命令是 Rails 可执行文件的封装。这么做有两个目的：确保你运行的所有依赖都是正确的版本；通过预载应用加速你 Rails 命令的初启动时间。
