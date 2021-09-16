Rails 拥有一个很有趣的特点，它对你的 web 应用结构有着严格的规定。也正因为这些规定，通过 Rails 开发一个 web 应用变得格外简单。接下来，让我们一起看看其中的原因。

## Models，Views 及 Controllers

在 1979 年，Trygve Reenskaug 建立了一种开发交互式应用的新体系。在他的设计中，一个应用被分为三种组件，分别是：models，views 及 controllers。

其中，`model` 负责维护应用的状态。不过有时这些状态只是瞬时的，目的只是为了完成与用户的交互。而有些状态却是需要长期保存的，通常将这种状态保存在应用外的数据库中。

model 中不仅仅包含数据，它也负责应用于相应数据的业务规则。例如，当价格大于 $20 时订单需要打折，订单 model 应该自行按上述规则运行打折业务。把业务规则的实现和数据归置在一起后，我们会有一种数据在任何情况下都不失效的感觉。所以 model 扮演着守门员和数据存储的角色。

`view` 通常负责利用 model 中的数据生成用户入口。例如，一个在线商城有一堆商品需要按类别展示。我们要通过 model 访问数据，并最终使用 view 向用户展示整理过的数据。尽管 view 可以通过不同的方式向用户展现数据，但它从不处理数据。view 的使命在展示完数据后就已完成。虽然会出现多个 view 访问同一个 model 的数据，但这些 view 的目的通常不尽相同。至于之前谈到的在线商城，肯定会有一个 view 用于展示商品，同时还有一些 view 被用于维护商品。

`controllers` 负责编排应用。controllers 会接收来自外部世界的事件（通常是由用户输入），并与相应 model 交互，最后向用户展示适当的 view。

model，view 及 controller 的组合就是众所周知的 MVC 架构。要了解它们如何协作可以看下图。

![](./images/3/3-1.png)

MVC 架构最初应用于传统的 GUI 应用，此架构的应用使开发者在开发时关注点分离，降低了应用的耦合度，最终使编码工作更加容易，并且代码的可维护性也得到了提高。每块业务都独立展开，并被归置在最合适的地方。使用 MVC 架构就如同建造一栋已经拥有了大梁的房屋，它使建造者能够更轻松、更结构化地处理余下的工作。在接下来的开发工作中，我们将大量使用 Rails 的功能，生成应用的 scaffolding。

Ruby on Rails 也是一个 MVC 框架。它规定你的应用将 model、view 和 controller 分别作为独立模块开发，然后 Rails 再将它们编排起来运行。使用 Rails 的其中一个优势就是可以基于默认配置开发，这样你便不需要编写大量的额外配置即可运行 Rails。所以约定大于配置便是 Rails 的哲学。

在 Rails 应用中，接收到的请求最先由路由处理，它将决定当前请求发送到应用中的具体位置，以及解析请求的方式。最终，controller 中的代码将被调用，被调用的方法在 Rails 中被称为 *action*。在 action 中可以查看请求的具体数据，也可以与 model 协作，也可以继续调用其他 action。不论如何，action 最后都要为 view 准备好向用户展示的信息。

Rails 处理请求的过程如下图所示。在下图的例子中，应用预先在界面中展示了一类商品，然后用户将商品添加至购物车中。添加商品的操作会发起请求 [http://localhost:3000/line_items?product_id=2](http://localhost:3000/line_items?product_id=2)，请求中的 `line_items` 表示应用中的一种资源，而 `2` 是商品的 ID。

![](./images/3/3-2.png)

路由组件用于接收外部的请求，并即时将请求拆解。请求中一般包含地址（`/line_items?product_id=2`），以及请求方式（上图的操作为 `Post` 请求，除此之外还有 GET、PUT、PATCH 及 DELETE）。在这个例子中，Rails 会将路径中的第一部分 `line_items` 解析为控制器的名称，将 `product_id` 解析为商品的 ID。按照 Rails 的习惯，`POST` 请求与 `create()` action 关联。所以经过分析，此请求指向 `LineItemsController` 中的 `create()` 方法（我们将在 **Name Conventions** 章节讨论 Rails 的命名规范）。

`create()` 方法会继续处理用户的请求，在当前例子中，它将查找用户当前的购物车（购物车的对象将由 model 管理）。同时，它也会通过 model 查找 ID 为 2 的商品的信息。最后将商品加入购物车。（想了解 model 和 controller 是如何处理业务数据的吗？controller 将决定做什么，而 model 将决定如何做。）

现在购物车已经加入了新商品，我们可以向用户展示相关信息。controller 在最后会调用 view 的代码，不过在运行 view 的代码之前，controller 还需要分配一些对象，使 view 可以通过 model 访问购物车。在 Rails 中，这些过程通常是隐性的，约定俗成的习惯会帮助我们通过 action 找到相应的 view。

上面就是关于 MVC web 应用的全部内容了。通过一些约定和对方法进行适当的隔离，你会发现代码变得更容易编写，同时应用也更加容易扩展和维护，这将给我们带来愉悦的编程体验。

如果 MVC 是简化代码分隔问题的一种方式，此时你可能会思考，为什么我们还需要 Ruby on Rails 这样的框架。答案非常直截了当，Rails 会帮你处理所有低级别的工作，如果这些工作由你亲自处理，你将被繁杂的细节打扰，而这些工作由 Rails 处理后，你将专注于应用的核心业务。接下来让我们看看 Rails 是如何做到的。

## Rails 对 Model 的支持

通常我们会将应用中的数据存储在关系型数据库中。如果是有序的信息也需要有序存储，比如购物车中的商品，客户的信息等。虽然博客、新闻类型的网站通常使用的是非结构化的文本，但它们也会选择使用数据库存储数据。

尽管你无法立即看到数据库背后的理论，但它确实是围绕数学集合论设计的。这对数据查看来说是个优点，但却使面向对象语言与关系型数据的结合变得困难。因为对象总是既包含数据也包含行为，而数据库只是一堆数据。有时要在面向对象体系中使用代码表述关联事物的操作是比较困难的，相反，有时在数据库体系中使用数据来表达面向对象体系中的关联关系也同样复杂。

经过一段时间，人们已经找到了处理数据关系和通过面向对象方式查看数据的方法。接下来，我们将了解 Rails 将关系型数据与对象映射的方法。

### Object-Relational Mapping

Object-relational mapping（ORM）库用于映射匹配数据库表与类。如果数据库有张叫做 `orders` 的表，我们的程序中也应该有个叫做 `Order` 的类与之对应。表中的每一行数据都对应类的一个对象，也就是说一条 order 数据表示 `Order` 类的一个对象。在对象中，属性对应具体的列。`Order` 会存在一些方法，用于获取和设置总量、营业税等等。

而且 Rails 用于封装数据库表的类会提供一组类级别的方法，可以通过这些方法进行表级别的操作。例如，我们需要按指定的 ID 查找订单，此时通过其中一个类级别的方法即可返回相应的 `Order` 对象。相应的 Ruby 代码如下所示：

```ruby
order = Order.find(1)
puts "Customer #{order.customer_id}, amount=$#{order.amount}"
```

有时，这些类级别的方法也会返回一组对象：

```ruby
Order.where(name: 'dave').each do |order|
  puts order.amount
end
```

当然，对应表中每一行数据的对象肯定会有一些相关的操作方法。 `save()` 就是常用方法之一，它向数据库存储一条数据：

```ruby
Order.where(name: 'dave').each do |order|
  order.pay_type = "Purchase order"
  order.save
end
```

所以，ORM 层会将表映射为类，而每条数据映射为对象，列则映射为对象中的属性。进行表级别的操作时使用类方法，操作具体的某条数据时使用对象方法。

在典型的 ORM 库中，你需要配置程序中实体与数据库的映射关系。使用这种的 ORM 工具的程序员通常会创建大量的 XML 文件，并且需要时常维护它们。

### Active Record

*Active Record* 是由 Rails 提供的 ORM 层。它完全符合标准的 ORM 模型：表映射类，每条数据映射对象，列映射对象的属性。但它的配置方式又与大多数 ORM 库有所不同。依托约定俗成的习惯和最佳默认配置，Active Record 将程序员需要亲自处理的配置压缩至最少。

我们通过使用 Active Record 封装 `orders` 表向你展示它的上述优点：

```ruby
require 'active_record'
class Order < ApplicationRecord
end

order = Order.find(1)
order.pay_type = "Purchase order"
order.save
```

前面的代码通过 `Order` 类查找 `id` 为 `1` 的 order 对象，并修改它的 `pay_type` 属性值。（直到目前为止，我们省略了创建数据库连接相关的代码）Active Record 极大的减少了我们亲自操作数据库的繁琐工作，使我们可以专注于业务逻辑。

但 Active Record 的功能不仅如此。当我们后面开发购物商城项目时，你将看到 Active Record 是如何与 Rails 的其他部分无缝衔接的。如果向应用发送一个包含业务数据的表单，Active Record 也能将其中的数据提取到 model 中。同时 Active Record 还支持复杂的数据验证，而且当表单数据验证失败时，Rails 的 view 也会提取并显示相应的错误信息。

所以 Active Record 是 Rails MVC 架构的坚实基础。

## Action Pack: View 和 Controller

通常 view 和 controller 都是 MVC 的一部分同时出现。controller 向 view 提供数据，也接收由 view 产生的请求。因为它们的紧密互动，Rails 便将它们封装为一个组件 *Action Pack*。

由于 Action Pack 是一个组件，所以不需要担心应用中的 controller 和 view 的代码会错乱。相反，Rails 在应用中将 controller 与 view 分开编写的目的只是为了控制逻辑与显示逻辑的代码更加清晰。

### 对 View 的支持

在 Rails 中，view 负责在浏览器表现应用的反馈，有时也展示被发送的邮件。简单来说，一个 view 就是一组 HTML 代码，用来展示被修饰过的文本。通常用于展示由 controller 中 action 创建的动态内容。

在 Rails 中，动态内容有三种方式由模板生成。最常用的模板方案是将 Ruby 代码片段嵌入 view 文件中，这种方式叫做 Embedded Ruby（ERB），在许多 web 框架中都使用类似的嵌入方式，比如 PHP 或 JavaServer Pages（JSP）。尽管这种方式十分灵活，但却与 MVC 的思想背道而驰。在 view 中嵌入代码的能力会提升将许多逻辑代码写入 view 的风险。所以这种方式要适度使用，如果过度使用将变成灾难。毕竟维护将关注点清晰分离的代码也是开发者的工作。

你也可以使用 ERB 构建 JavaScript 代码片段，它将在服务器端完成构建，并在浏览器中运行。这对于创建动态的 Ajax 接口是个优势。我们会在 `Iteration F2: Creating an Ajax Based Card` 章节中讨论相关知识。

Rails 也提供了构建 XML 或 JSON 的库，它们都可以在 ERB 中使用 ruby 代码生成。生成的 XML 或 JSON 的结构将与代码的结构保持一致。

### 以及 Controller

Rails 中的 controller 是应用的逻辑中心。它负责协调用户、view 和 model 之间的交互。不过因为 Rails 处理了大量的幕后工作，我们只需要编写与应用业务相关的代码即可，这使得 controller 中代码极易编写并易于维护。

除此之外，controller 还拥有几项重要的功能：

- 它负责将外部的请求路由至内部的 action，也能极好地处理对人友好的 URL。
- 它还能管理缓存，这个能力可以极大地提高应用的执行效率。
- 它还管理 helper 模块，helper 模块拥有 view 模板的能力，通过它可以降低 view 模板中堆集的代码块。
- 最后，它还负责 session 的管理，这个能力可以让用户产生与我们的应用持续交互的感觉。

我们已经在 `Hello, Rails!` 章节了解和修改过 controller 的代码，在后面应用的开发中我们也会接触不少的 controller，比如 `Iteration C1: Creating the Catalog Listing` 中的 products controller。

这章我们已经学习了很多关于 Rails 的知识。但是在继续后面的学习之前，还有一些关于 Ruby 语言的知识需要简单了解。
