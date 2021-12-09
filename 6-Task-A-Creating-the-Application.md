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


