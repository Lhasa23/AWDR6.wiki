我们的第一个开发任务是创建一个 web 供我们维护商品信息——创建新商品，编辑已有商品，删除不再需要的商品等等。我们会在多个小迭代内进行开发，这里的“小”意思是可以以分钟计量。一个典型的迭代包括许多步骤，比如迭代 C，就包含了步骤 C1，C2，C3等等。在本个迭代中包含了两步。

让我们开始吧。

## 迭代 A1: 创建商品维护应用

Depot 应用的核心是一个数据库。在正式开发之前先安装、配置、测试好数据库，可以减少后续很多令人头疼的问题。如果你还不确定自己想要什么，那就全部使用默认配置，这会让一开始的开发变得简单。如果你确切的知道自己需要什么，Rails 也提供了十分简单的方法来制作你的配置。

### 创建一个 Rails 应用

在章节 *创建一个新应用 Page21* 中，你已经学会了如何创建一个新 Rails 应用。在这里我们进行同样的操作。先去命令行，然后输入 `rails new` 后接我们的项目名。从这里开始，我们的项目叫做 **depot**，所以你要确保所在目录下不存在同名文件夹，然后输入以下代码：

```bash
work> rails new depot
```

执行命令后我们可以看到命令行滚动着出现了一大串输出。当滚动停止以后，我们发现所在目录下出现了一个新文件夹——**depot**。这个文件夹就是我们将来的工作区：

```bash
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

对于本应用，我们将使用开源的 SQLite 数据库（如果你的代码跟着本书跟随学习，那这个数据库将是必需）。我们使用 SQLite version3。

SQLite3 是 Rails 开发中的默认数据库，并且已经在本书的 *第一章 安装 Rails Page3* 中完成了安装。使用 SQLite3 创建数据库没有必要的步骤，也不需要特定的帐号和密码来登陆。现在你可以体验到顺其自然的好处（或者，“约定大于配置”，这是 Rails 百说不厌——ad nauseam——的格言）。

如果对你来说使用其他数据库服务更重要，那么接下来的创建数据库和访问授权的命令将会不同。你可以在[使用 Ruby on Rails 指南来配置你的 Rails 应用](http://guides.rubyonrails.org/configuring.html#configuring-a-dat)的数据库配置部分找到一些帮助性文档。

### 生成一个 Scaffold

回到 *第五章 Depot 做了什么 -> 数据 Page67* 中我们对于应用数据的初始猜想，我们草拟了 `products` 表中的内容。现在让我们实现它。我们需要创建：一个数据表，一个 Rails `model` 让我们的应用可以使用这个表，一堆 `views` 来装饰用户使用的接口，一个 `controller` 来组织这个应用。
