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

你可以发送信息的方式调用对象的方法，信息中需要包含方法名称和该方法需要的若干参数。当对象接收到信息时，它会在自己所属的类中查找对应的方法。接下来让我们看看一些方法的调用：

```ruby
"dave".length
line_item_one.quantity()
cart.add_line_imte(next_purchase)
submit_tag "Add to Cart"
```

在调用方法时小括号可写可不写。在 Rails 应用中，你会发现多数方法在调用时都会加上小括号，因为这样看起来更像命令或声明，而还是对象中的属性。

如同 Ruby 中的构造方法一样，其他方法也拥有自己的名字。Ruby 中给方法取名有一些特殊的规则需要遵守，而这些规则你很少会在其他语言中看到。

### Ruby 的命名规则

局部变量、方法参数和方法名称都要以小写字母开头，多个词之间使用下划线连接，比如 `order`，`line_item` 和 `xr2000` 都符合规范。实例变量通常以 `@` 符号开头，比如 `@quantity` 和 `@product_id`。按照 Ruby 的规范如果方法名或变量名存在多个词时使用下划线连接（所以 `line_item` 比 `lineitem` 更符合规范）。

类名、模块名和常量名必须以大写字母开头。如果出现多个词需要使用首字母大写的规则连接，而还是下划线。类名通常会像这样，`Object`，`PurchaseOrder` 及 `LineItem`。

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

你不需要使用分号作为一句代码的结尾，只要通过换行就可以分隔两句代码。Ruby 中的注释以 # 开头，直到整行的末尾。代码的缩进并不那么重要（事实上两个字符的缩进是 Ruby 中的标准作法）。

Ruby 并不会使用花括号划分一组代码和定义（例如方法和类）的边界。不过 Ruby 会通过 `end` 关键词划分边界。`return` 是可选的，如果没有使用 `return` 方法会将最后一个表达式的结果返回。
