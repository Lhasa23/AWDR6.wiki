许多 Rails 的初学者都是刚接触 Ruby。如果你曾经使用过 Java、JavaScript、PHP、Perl 或 Python，Ruby 对于你来说将会十分容易上手。

这章并不会全面地讲解 Ruby。有些话题我们并不会讲到，比如运算符的优先级问题（在 Ruby 中运算符的优先级与大多数语言类似）。本章的目的只是带你通过解释大量的 Ruby 示例让你对 Ruby 有基本的了解。

本章从 *Programming Ruby* 一书中借鉴了大量内容。如果你觉得自己需要学习更多的 Ruby 相关知识，我们更加建议你按照 *Programming Ruby* 中的 Ruby 的 classes、modules 和 libraries 顺序学习。接下来我们一起学习 Ruby。

## Ruby 是一门面向对象语言

你在 Ruby 中操作的每个东西都是一个对象，并且你操作对象产生的结果本身也是对象。

当你在编写面向对象的代码时，你通常会从真实的世界中获取模型的理念。一般情况下，在模型设计阶段，你需要发现事物的种类。在一个网上商城中，货物商品就是一个种类。在 Ruby 中通过 class 表现每个不同的种类。你可以将这些类视为不同的工厂，它们可以产生对象，也就是类的实例。一个对象包含状态（比如数量和商品 ID）和用于操作状态的方法（比如用于计算商品库存的方法）。我们会在 *Classes* 章节讲述如何创建类。

你通过 *constructor(构造方法)* 创建对象，它是类中一种特殊的方法。标准的构造方法叫做 `new()`。如果提供一个 LineItem 类，你可以按照下面的方法创建相应的对象：

```ruby
line_item_one = LineItem.new
line_item_one.quantity = 1
line_item_one.sku      = "AUTO_B_00"
```

你可以通过方法名称和该方法需要的若干参数等信息调用对象中的方法。当对象接收到信息时，它会在自己所属的类中查找对应的方法。接下来让我们看看一些方法的调用：

```ruby
"dave".length
line_item_one.quantity()
cart.add_line_item(next_purchase)
submit_tag "Add to Cart"
```

在调用方法时小括号可写可不写。在 Rails 应用中，你会发现多数方法在调用时都会加上小括号，因为这样看起来更像命令或声明，而不是对象中的属性。

如同 Ruby 中的构造方法一样，其他方法也拥有自己的名字。Ruby 中给方法取名有一些特殊的规则需要遵守，而这些规则你很少会在其他语言中看到。

### Ruby 的命名规则

局部变量、方法参数和方法名称都要以小写字母开头，多个词之间使用下划线连接，比如 `order`，`line_item` 和 `xr2000` 都符合规范。实例变量通常以 `@` 符号开头，比如 `@quantity` 和 `@product_id`。按照 Ruby 的规范如果方法名或变量名存在多个词时使用下划线连接（所以 `line_item` 比 `lineitem` 更符合规范）。

类名、模块名和常量名必须以大写字母开头。如果出现多个词需要使用驼峰的规则连接，而不是下划线。类名通常会像这样，`Object`，`PurchaseOrder` 及 `LineItem`。

Rails 中也会用 *symbol* 区分事物。特别是命名方法变量和在哈希中进行查询时，可以将 symbol 作为 key 使用。示例如下：

```ruby
redirecty_to :action => "edit", :id => params[:id]
```

正如你所见，symbol 看起来就像一个变量名，但它将冒号作为了前缀。关于 symbol 的示例还有：`:action`，`:line_items` 及 `:id`。你可以认为 symbol 就是神奇的字符串常量。或者，你可以认为冒号表示为事物命名，比如 `:id` 就是将事物命名为 `id`。

现在我们已经对方法有了粗浅的了解，接下来就学习如何定义方法吧。

### 方法

我们首先编写一个令人愉快的方法，它会和人们发出问候。然后调用此方法两次：

```ruby
def say_goodnight(name)
  result = 'Good night, ' + name
  return result
end

# Time for bed
puts say_goodnight('Mary-Ellen') #=> 'Good night, Mary-Ellen'
puts say_goodnight('John-Boy')   #=> 'Good night, John-Boy'
```

在上面的例子中，我们不仅定义了方法，还对它进行了两次调用。并且在示例中，我们通过 `puts()` 方法在新的一行中打印结果。

你不需要使用分号作为一句代码的结尾，只要通过换行就可以分隔两句代码。Ruby 中的注释以 # 开头，直到整行的末尾。代码的缩进并不那么重要（事实上两个字符的缩进是 Ruby 中的标准做法）。

Ruby 并不会使用花括号划分一组代码和定义（例如方法和类）的边界。不过 Ruby 会通过 `end` 关键词划分边界。`return` 是可选的，如果没有使用 `return` ，方法会将最后一个表达式的结果返回。

## 数据类型

虽然 Ruby 中的所有东西都是对象，但还是有一些数据类型，或是定义一个特定的字面量时，Ruby 都会对它们做特殊的语法支持。接下来，我们使用一些简单的字符串或字符拼接来学习下面的内容。

### Strings

上一个例子也展示了一些 Ruby 的字符对象。有一种创建 string 对象的方式是创建一个 string 字面量，写法是在单引号或双引号之间输入一串字符。两种引号模式的区别在于构建字面量时 Ruby 对字符串的处理工作量大小不同。使用单引号时，Ruby 的处理工作量很少。如果把表达式输入单引号中，这个表达式就会变成纯字符串。

如果使用双引号，Ruby 还会做更多的处理。首先，Ruby 会寻找以反斜杠字符开头的序列，然后用二进制值替代他们。这类字符最常见的是 `\n`，它将会被一个换行符替代。当你在控制台里面写入一个含有换行的字符串时，`\n` 会强制换行。

第二，Ruby 允许在双引号字符串中插入表达式。在这种字符串中，表达式序列 `#{expression}` 将被替换为表达式的运行结果。我们用这种方式重写上一节的方法：

```ruby
def say_goodnight(name)
  "Goodnight, #{name.capitalize}"
end
puts say_goodnight('pa')
```

当 Ruby 构造这个字符串对象时，会先获取 `name` 的当前值并把这个值替换表达式放入字符串。几乎所有复杂表达式都可以放入 `#{...}` 结构。就像这里我们触发了 `capitalize()`（所有字符串都能调用该方法），来使得参数的输出变成首字母大写的形式。

字符串是一种相当原始的数据类型，包含一个有序的字节或字符的集合。Ruby 也提供了通过 *数组* 和 *哈希* 来创建任意对象集合的能力。

### Arrays and Hashes

Ruby 的数组和哈希是有序集合。这两种数据类型都是存储一个可以通过键访问的对象的集合。对于数组，键是一个整型数字；而哈希支持任意对象作为键。这两种类型都会根据需要增长容量用于容纳新元素。从数组中获取一个元素比从哈希中获取更有效率，但是哈希更灵活。任意单一一个数组或者哈希都可以容纳完全不同的数据类型；比如，你可以声明一个数组，其中包含一个整型数字，一个字符串，和一个浮点型数字。

你可以使用数组字面量——用一对方括号包围起来的一组元素的集合——来创建并初始化一个新的数组对象。给定一个数组对象，你可以使用方括号加索引的方式访问任意一个元素。例如下例，数组的索引从 0 开始：

```ruby
a = [1, 'cat', 3.14]     # array with three elements
a[0]                     # access the first element (1)
a[2] = nil               # set the third element
                         # array now [ 1, 'cat',nil ]
```

你可能已经注意到我们在例子中使用了一个特定值 `nil`。在很多语言中，`nil`(或 `null`) 的概念都是无对象。而在 Ruby 中并不是这样， `nil` 像其他数据一样也是一个对象，出现 `nil` 的情况代表 ***无***。

`<<()` 方法通常用在数组中。用于向数组中追加一个方法接收到的单一值：

```ruby
ages = []
for person in @people
  ages << person.age
end
```

Ruby 有一个创建字符数组的快捷方式：

```ruby
a = ['ant', 'bee', 'cat', 'dog', 'elk']
# this is the same:
a = %w{ ant bee cat dog elk }
```

Ruby 中的哈希与数组类似。只不过哈希字面量使用花括号声明而不是方括号。使用字面量声明的方式必须为每一个元素提供两个对象：一个作为键 `key`，另一个是值 `value`。例如，你想要一个乐器以及它们在管弦乐队中的位置的集合：

```ruby
inst_section= {
  :cello => 'string',
  :clarinet => 'woodwind',
  :drum => 'percussion',
  :oboe => 'woodwind',
  :trumpet => 'brass',
  :violin => 'string'
}
```

`=>` 符号左侧的是 `key`，右侧是相对应的 `value`。同一个哈希内的键需要互不相同。如果有两个同样的键 `:drum`，后写的值将会覆盖前面相同键的值。哈希的键和值可以是任意对象：你可以在一个哈希中，定义它的一些值为数组、或是另一些哈希、或是其他的对象。在 Rails 中，哈希可以用 `symbol` 作为键。Rails 中的哈希都做过一些微小的处理，以便使用者在插入和寻找值的时候可以交替使用 `string` 和 `symbol` 作为键。

使用 `symbol` 作为键是一种很通用的做法，因此 Ruby 提供了一种特别的语法以节约打字频率。

```ruby
inst_section = {
  cello: 'string',
  clarinet: 'woodwind',
  drum: 'percussion',
  oboe: 'woodwind',
  trumpet: 'brass',
  violin: 'string'
}
```

你可以按你喜好选择语法。你甚至可以在一个哈希的定义里面混用两种方式。当然，如果你需要定义一个非 `symbol` 的键，就必须使用 `=>` 语法。还有一点需要注意：如果哈希的值也是 `symbol`，那么在使用第二种语法的时候，两个冒号之间至少要有一个空格，否则就会抛出一个语法错误。

```ruby
inst_section = {
  cello: :string,
  clarinet: :woodwind,
  drum: :percussion,
  oboe: :woodwind,
  trumpet: :brass,
  violin: :string,
}
```

哈希也可以和数组一样使用方括号索引获取相应的值：

```ruby
inst_section[:oboe]    #=> :woodwind
inst_section[:cello]   #=> :string
inst_section[:bassoon] #=> nil
```

如上例所示，当获取值时使用的索引不存在时，哈希将会返回 `nil`。`nil` 在条件判断时是 `false` 值，使用者可以很轻易的判断。

你可以在函数调用的时候把哈希作为参数传递。但只有把哈希作为最后一个参数传递时，Ruby 才允许你省略花括号。Rails 中大量使用了这种特性。下面的代码展示了将一个含有两个元素的哈希传给 `redirect_to()` 方法。请注意，这与 Ruby 用于关键字参数的语法相同：

```ruby
redirect_to action: 'show', id: product.id
```

接下来还有一个数据类型值得关注：正则表达式。

### 正则表达式

正则表达式可以在字符串中匹配对应 *pattern（模式）* 的字符。在 Ruby 中可以通过 `/patten/` 或 `%r{patten}` 的方式声明正则表达式。

例如，我们可以用 `/Perl|Python/` 表达式匹配字符串的 Perl 或 Python 文本。

首先是通过斜杠界定了正则表达式，然后通过竖线符 `|` 将两段要匹配的字符结合。竖线符表示要么匹配左侧的表达式，要么匹配右侧的表达式，在这个例子中就是匹配 Perl 或 Python。在模式中你也可以使用小括号，就如同在数学表达式中一样，所以我们可以将此例中的表达式改写为 `/P(erl|ython)/`。在代码中通过 `=~` 运算符使字符串与正则表达式发生运算。

```ruby
if line =~ /P(erl|ython)/
  puts "There seems to be another scripting language here"
end
```

你还可以在表达式中使用 *repetition（重复）* 表达字符的重复方式。比如 `/ab+c/` 表示字符 a 之后紧跟一个或多个字符 b，接着紧跟一个字符 c。如果将加号修改为星号，`/ab*c/` 表示一个字符 a，零个或多个字符 b 及一个字符 c 组成的字符串。

反斜杠一般作为特殊字符串的开头，一般情况下 `\d` 匹配任意数字，`\s` 匹配空格字符等，`\w` 匹配任意字母组成的单词，`\A` 匹配一个字符串的开始，`\z` 匹配一个字符串的结尾。在其他字符前加反斜杠表示匹配这个字符本身，比如 `\.`。

正则表达式是一个深刻而且复杂的命题；这一小节内容仅仅是流于表面。推荐看书籍 *PickAxe*，里面有完整的论述。

本书后面只会简单的使用正则表达式。

随着数据类型被简单介绍完，接下来学习逻辑结构。

## 逻辑

函数调用可以看作是单一的陈述语句。Ruby 同时提供了大量方法来决定函数的循环和函数的调用顺序。

### 控制结构

Ruby 包含所有常规的控制结构，例如 `if` 语句和 `while` 循环。Java，C 和 Perl 编程者可能会因为这类结构的主体缺少花括号包围而感到困惑。但是，Ruby 使用了 `end` 关键字来标识主体结束的位置：

```ruby
if count> 10
  puts "Tryagain"
elsif tries== 3
  puts "Youlose"
else
  puts "Entera number"
end
```

同样，`while` 语句也由 `end` 标识结束：

```ruby
while weight < 100 and num_pallets <= 30
  pallet = next_pallet()
  weight += pallet.weight
  num_pallets += 1
end
```

Ruby 还包含了这些语句的变体：`unless` 与 `if` 类似，不同之处在于 `unless` 会检查条件为 *非*真 的情况。同样的， `until` 与 `while` 类似，不同之处在于 `until` 会持续循环直到条件为 真 为止。

如果 `if`，`unless`，`while`，`until` 语句中的主体只有一句表达式，就可以使用 Ruby 提供的一种十分有用的简写：语句修饰符。只需要先写下那句表达式，紧接着写下修饰符关键字和相应的条件：

```ruby
puts "Danger,WillRobinson" if radiation > 3000
distance = distance * 1.2 while distance < 100
```

虽然 `if` 语句在 Ruby 应用中使用的十分普遍，但是 Ruby 语言的初学者通常还会因为几乎找不到循环结构而感到惊讶。这是因为 *代码块* 与 *迭代器* 代替了普通的循环结构。

### 代码块与迭代器

代码块是一种由花括号或者 `do...end` 包围起来的代码分支。一种约定俗成的用法是单一表达式使用花括号包围，而多行代码块使用 `do/end` 包围：

```ruby
{ puts "Hello" }        # this is a block
do                      ###
  club.enroll(person)   # and so is this
  person.socialize      #
end                     ###
```

要将代码块传递给一个函数，请将代码块放在方法的参数（如果有参数的话）之后。换种说法，就是把代码块的开头放在包含函数调用的起始行的末尾。如下代码，代码块 `puts "hi"` 与函数 `greet()` 连接：

```ruby
greet { puts "hi" }
```

如果函数有参数，把参数放在代码块前：

```ruby
verbose_greet("Dave", "loyalcustomer")  { puts "Hi" }
```

一个函数可以一次或多次触发与它连接的一个代码块，触发方式是使用 `yeild` 语句。你可以认为 `yeild` 是某种类似函数调用的东西，作用是使用 `yeild` 在函数内调用与这个函数连接的代码块。

你可以通过给 `yeild` 传参的方式给代码块传值。在代码块中，你可以在 `|...|` 之间罗列参数名来接收参数。

代码块的存在遍布 Ruby 应用。它们通常与迭代器——返回类似集合的连续元素的函数——配合，例如数组：

```ruby
animals = %w( ant bee cat dog elk )  # create an array
animals.each { |animal| puts animal } # iterate over the  contents
```

任何一个整型数字 N 都可以调用 `times()` 函数，意思是触发 N 次连接的代码块：

```ruby
3.times { print "Ho! " }  # => Ho! Ho! Ho!
```

`&` 前缀的操作符允许函数通过命名参数的方式使用一个代码块：

```ruby
def wrap &b
  print "Santasays: "
  3.times(&b)
  print "\n"
end
wrap { print "Ho! " }
```

在代码块或者一个函数中，执行都是连续的，除非异常发生。

### 异常

异常是 `Exception` 类或其子类的对象。`raise` 函数可以抛出一个异常。同时打断代码的执行流程。然后，Ruby 回头查找调用栈中可以处理这段异常的代码。

函数和代码块都由 `begin` 和 `end` 关键字包裹，在中间使用 `rescue` 语法拦截特定类型的异常：

```ruby
begin
  content = load_blog_data(file_name)
rescue BlogDataNotFound
  STDERR.puts "File #{file_name} not found"
rescue BlogDataFormatError
  STDERR.puts "Invalid blog data in #{file_name} format"
rescue Exception => exc
  STDERR.puts "General error loading #{file_name}: #{exc.message}"
end
```

`rescue` 语法可以直接放在函数定义的最外层，而无需将内容包裹在 `begin/end` 代码块中。

我们对控制流的简要介绍到此结束，经过这小节的学习你有了创建更复杂结构的基本知识。

## 组织代码结构

Ruby 中有两个关于组织代码结构的基本方法，class 和 module。接下来会依次讲解它们。

### Classes

下面是一段 Ruby 中的类定义：

```ruby
class Order < ApplicationRecord
  has_many :line_items

  def self.find_all_unpaid
    self.where('paid = 0')
  end

  def total
    sum = 0
    line_items.each { |li| sum += li.total }
    sum
  end
end
```

类的定义以 `class` 关键字开始，接着是类名（类名必须以大写字母开头）。`Order` 是 `ApplicationRecord` 的子类。

Rails 大量使用了类级别的定义。比如，上述例子中的 `has_many` 便是一个定义于 Active Record 中的类级别方法，它可以像 `Order` 类中那样调用。通常这种方法对类进行断言，所以在本书中我们称其为 *declarations（声明）*。

在类的代码体中，你可以定义类方法和实例方法。为方法名加上 `self.` 前缀便可以使其成为类方法，它可以通过类直接调用。在上述例子中，我们可以在应用中的任何地方直接调用类方法，如下：

```ruby
to_collect = Order.find_all_unpaid
```

类的实例对象会将状态作为 *instance variables（实例变量）* 管理。实例变量都以 `@` 符开头，并且在类的所有实例方法中都可以直接调用。每个对象都会有一组独立的实例变量。

在类的外部无法直接访问实例变量。如果想在类外部访问，可以通过方法返回实例变量的值。

```ruby
class Greeter
  def initialize(name)
    @name = name
  end

  def name
    @name
  end

  def name=(new_name)
    @name = new_name
  end
end

g = Greeter.new("Barney")
g.name  # => Barney
g.name = "Betty"
g.name  # => Betty
```

Ruby 为你提供了更加便利的方式声明这些访问方法（这对于懒得编写 getter 和 setter 方法的人们来说是个好消息）：

```ruby
class Greeter
  attr_accessor :name    # create reader and writer methods
  attr_reader :greeting  # create reader only
  attr_writer :age       # create writer only
end
```

类中的实例方法访问权限默认是公共的，任何人都可以调用它。不过你也许想要为了其他实例的使用而重载它：

```ruby
class MyClass
  def m1    # this method is public
  end

  protected

  def m2    # this method is protected
  end

  private

  def m3    # this method is private
  end
end
```

`private` 声明的限制最严格，实例方法只能在同一个实例内部被调用。protected 方法在同一个实例中，同一个类或其子类的不同实例中都可以被调用。

类并不是 Ruby 中唯一的代码组织结构。另外还有一种代码组织结构叫做 `module`。

### Modules

module 与类是类似的，它们都是一组方法、常量及其他 module 和类的集合。与类不同的是，我们并不能基于 module 创建对象。

module 主要有两个功能。首先，它扮演着命名空间的角色，这样可以使在其他地方被定义的同名方法避免冲突。其次，它还允许你在类之间共享方法。如果一个类混合使用了 module，这个 module 中的方法也可以被类使用，就如同在类中定义了此方法一样。而且多个类可能结合同一个 module，这样可以不通过继承便使用相同的方法，并且在一个类中结合多个 module 也是可行的。

helper 方法就是 Rails 中使用 module 的优秀实践。Rails 会将 helper 方法自动结合至相应的 view 模板中。比如，如果你想编写一个 store controller 触发的 view 中调用的 helper 方法，你可以将其定义为 module，并编写在 `app/helpers/store_helper.rb` 文件中：

```ruby
module StoreHelper
  def capitalize_words(string)
    string.split(' ').map { |word| word.capitalize }.join(' ')
  end
end
```

Ruby 标准库中还有一个值得一提的部分，它也常常在 Rails 中使用，它便是 YAML。

### YAML

YAML 是一个递归首字母缩写词，全称是 YAML Ain't Markup Language。在 Rails 中，YAML 通常被用作定义配置文件的内容，比如数据库、测试数据及多语言翻译的配置。例如：

```yml
development:
  adapter: sqlite3
  database: db/development.sqlite3
  pool: 5
  timeout: 5000
```

在 YAML 中，缩进起着关键性作用，上例中的 `development` 就拥有四个键值对，它们通过冒号分隔。Ruby 在应用中将 YAML 作为一种通用的表现数据的方式，也包括与人们的交互中。

## 编排对象

Ruby 能够将对象转换为字节流并存储在应用外部，这个过程叫做 *marshaling（编排）*。被存储的对象可以被应用（或者另一个应用）中的其他实例读取，并将其重组为原始对象的拷贝。

不过当你编排对象时可能存在两个问题。第一个问题是有些对象并不支持被编排，当你编排对象中的绑定关系、方法对象、IO 类的实例、单例对象、以及匿名类或匿名 module 时，都会抛出 `TypeError` 错误。

另一个问题是当你加载被编排的对象时，Ruby 必须知道这个对象的类的定义（以及它包含的所有对象的类的定义）。

Rails 通过编排的方式存储 session 数据。如果你通过 Rails 动态加载类，在重组 session 数据时，其中某个对象的类可能尚未定义。基于这个原因，需要在 controller 中通过 `model` 声明列举所有需要编排的 model，通过预先加载的方式使编排工作得以正常进行。

目前你已经了解了关于 Ruby 的所有基础知识，接下来的学习将会提升一些难度，我们将把之前的知识整合为几个示例。并且还会向你介绍一些常用的特殊功能，以帮助你更加顺畅地使用 Rails 编码。

## 把所有要点综合到一起

接下来看一个例子，它很好的向我们展示了 Rails 是如何把大量的 Ruby 特性组合起来，使得你的代码表达能力更强。这个例子在之前的章节中（*Generating the Scaffold, on page 70*）出现过。现在，我们要关注这个例子中有关于 Ruby 语言的方面：

```ruby
class CreateProducts < ActiveRecord::Migration[6.0]
  def change
    create_table :products do |t|
      t.string :title
      t.text :description
      t.string :image_url
      t.decimal :price, precision: 8, scale: 2

      t.timestamps
    end
  end
end
```

哪怕你对 Ruby 完全不了解，你大概还是可以辨认这段代码创建了一个名叫 `products` 的表。这个表创建完成后定义了 `title`, `description`, `image_url` 和 `price` 四个字段，还有一些时间戳（我们会在22章介绍这些内容：*Chapter 22, Migrations, on page 413*）。

现在让我们从 Ruby 的视角重新审视一遍这个例子。我们定义了一个名叫 `CreateProducts` 的类，这个类继承自 `ActiveRecord` 模块中 6.0 版本的 `Migration` 类，这个版本的 `Migration` 是 Rails6 的推荐配置。接下来我们定义了一个 `change()` 函数。这个函数调用了 `create_table()` 函数（定义在 `ActiveRecord::Migration` 中）。通过 `symbol` 类型传递了一个表名。

`create_table()` 的第二个参数传递了一个代码块，用于在表创建之前执行。当调用这个代码块时，传递一个叫 `t` 的对象，这个对象用于生成一些列的字段。Rails 在 `t` 对象中定义了大量函数——这些函数以常见的数据类型命名。当这些函数被调用时，就轻而易举的添加了一个字段定义——只需要不断的累积字段名定义即可。

`decimal` 定义也会接受一些可选参数，比如可以接受一个哈希。

对于 Ruby 的初学者来说，他们会觉得这就像在一个简单的任务中投入了大量的臃肿复杂的机制。但对于熟悉 Ruby 的人来说，这些机制一点也不臃肿。Rails 大量使用 Ruby 提供的工具，使定义操作（例如 migration 任务）尽可能简单和具有更强的表达能力。即使是 Ruby 的一些小特性也有助于提高整体上的可读性和创作简易度，例如可选的圆括号和花括号。

最后我们来介绍这些小特性——或者你可以说是一些特性的惯用组合——通常会让 Ruby 的初学者一头雾水。就用这些特性来结束这一章的学习。

## Ruby 俚语

有意思的是，很多看似毫无关联的 Ruby 特性都能互相结合起来，这些特性结合而产生的习惯用法通常使初学者一头雾水。接下来介绍一些常见用法：

`empty!` 和 `empty?` 函数

  Ruby 函数名可以用感叹号（*bang* 函数）和问号（断言函数）结尾。*Bang* 函数通常对调用者做一些破坏性的事情。断言函数会基于判断条件返回 `true` 或 `false`。

`a || b`

  `a || b`表达式用来评估 `a`：如果 `a` 不是 `false` 或 `nil`，则评估中止，表达式返回 `a`；否则，返回 `b`。常见用法是将第二个值设为一个默认值，如果第一个值不存在或未设置，则返回默认值。

`a ||= b`

  这个赋值表达式支持一系列的简写形式：`a op= b` 即是 `a = a op b` 的简写。例如：

  ```ruby
  count += 1         # same as count = count + 1
  price *= discount  # price = price * discount
  count ||= 0        # count = count || 0
  ```

`obj = self.new`

  有时类函数需要创建一个所属类的实例：

  ```ruby
  class Person < ApplicationRecord
    def self.for_dave
      Person.new(name: 'Dave')
    end
  end
  ```

  这个函数可以返回一个新的 `Person` 的实例。子类也可以继承这个类：

  ```ruby
  class Employee < Person
    # ..
  end
  
  dave = Employee.for_dave  # returns a Person
  ```

  `for_dave()` 函数强制返回了 `Person` 的实例，即使是调用了 `Employee.for_dave` 也返回同样的结果。在函数定义里使用 `self.new` 代替 `Person.new`，那么就会返回调用者的类 `Employee` 的实例。

`lambda`

  `lambda` 表达式会将一个代码块转换为 `Proc` 对象。而 lambda 从 Ruby 1.9 开始加入了另一种语法 `->`。Rails 团队更加偏爱后一种语法，并将作为了主要的代码风格。你可以在 *Scopes* 章节了解具体示例。

`require File.expand_path('../../config/environment', __FILE__)`

  Ruby 的 `require` 方法可以将外部的资源加载至应用中。它可以被用来引入第三库中的代码以及我们应用依赖的类。一般用法都是让 Ruby 查找指定路径列表下的文件，也就是通过 `LOAD_PATH`。

  有时我们需要引入特定的文件，可以通过向 `require` 传递完整的文件路径实现。这种做法存在一个问题，我们的用户可能将应代码安装在任何地方，此时我们将无法得知文件的完整路径。

  不过无论应用被安装在任意地方，按照相对路径引入文件都是可行的。基于上述原因，我们需要通过向 `File.expand_path()` 方法传递文件的相对路径，并构造目标文件的绝对路径，这样就可以通过文件的绝对路径将其引入（一定注意参数中还有 `__FILE__`）。

另外，下面的几个网站也提供了许多关于 Ruby 俚语和陷阱的优质资源。

- [http://www.ruby-lang.org/en/documentation/ruby-from-other-languages/](http://www.ruby-lang.org/en/documentation/ruby-from-other-languages/)
- [http://en.wikipedia.org/wiki/Ruby_programming_language](http://en.wikipedia.org/wiki/Ruby_programming_language)
- [http://www.zenspider.com/Languages/Ruby/QuickRef.htmlBy](http://www.zenspider.com/Languages/Ruby/QuickRef.htmlBy)

这些知识将会为你打下坚实的基础。而且你已经安装了 Rails，你完全可以通过制作一些简单的应用验证你所学到的知识，这样即可以一边了解 Rails 的主要知识，也可以回顾 Ruby 语言的基础。现在是时候利用我们掌握的知识编写一下更大、更复杂的应用了。
