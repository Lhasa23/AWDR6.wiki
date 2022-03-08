现在我们有了一个初始化的商品 model，有了一个完整的对这些数据进行维护的应用。在这一章我们会关注为 model 添加更多的防护措施——就像是，确保数据中出现的错误永远不会被提交给数据库——要在我们开始后续章节开发 Depot 应用的其他部分之前完成。

## 迭代 B1：验证！

当客户开始尝试迭代 A1 完成的结果时，她好像注意到了什么东西。如果她输入了一个不合法的价格或是忘记设置一个商品描述，应用还是会开心的接受表单数据然后在数据库中添加一条。一条忘写的描述可能只会造成尴尬，如果是价值 $0.00 的商品那就会造成实际的损失，所以她要求我们在应用中加入验证。如果一条商品没有标题和描述，或是没有合法的封面 URL，或是没有合法的价格，那它就不能被允许入库。

那么，我们把验证放在哪呢？model 层就是代码与数据库之间的守门员。我们的应用在从数据库中存取数据时一定会先经过 model 层。这个特性使得 model 是一个放置验证的理想层级；无论数据是来自前端表单，还是来自应用中程序化的操作，都能得到验证。如果 model 在写入数据库前检查数据，那数据库就能避免写入脏数据。

让我们看看 model 类的源代码（在文件 *app/models/product.rb* 中）

```ruby
class Product < ApplicationRecord
end
```

加入验证应当做的非常干净。让我们先从文字区域在写入数据库前不能为空开始验证。我们通过在现有 model 中加入一些代码来实现它：

```ruby
validates :title, :description, :image_url, presence: true
```
`validates()` 函数是一个标准的 Rails 校验器。它可以使用一个或多个条件验证一个或多个 model 区域。

`presence: true` 告知了校验器检查现有的每一个命名区域，并保证它们的内容不为空。以下截图展示了当我们提交空数据的话会发生什么。试试访问 [http://localhost:3000/products/new](http://localhost:3000/products/new) 并且提交一下空表单。结果十分让人印象深刻：出错的区域被高亮了，并且错误信息被总结成了一个很好的列表放在表单顶部。对于只加了一行代码的我们来说这并不坏。你可能也注意到了在编辑并且保存完 *product.rb* 文件之后，你并没有重启应用来使用变化。相同的重载导致 Rails 注意到用在 schema 上的早期变化，这也意味着 Rails 会一直使用代码的最新版本。

![](./images/7/7-1.png)

我们也可能验证一下价格的合法性，价格必须是正数。我们愉快的使用 `numericality()` 选项来验证价格是一个合法数。我们为 `:greater_than_or_equal_to` 选项传入数字 0.01：

```ruby
validates :price, numericality: { greater_than_or equal_to: 0.01 }
```

现在，如果我们为商品添加一个不合法的价格，就会如下图一样展示错误信息：

![](./images/7/7-2.png)

为什么价格验证使用 0.01，而不是 0？用户有可能输入 0.001 这样的价格。而数据库中只能保存十进制小数点后两位，0.001 保存后将会变成 0，即使它一开始与 0 相比时能够通过验证。检查确保数字至少有一个分钱位，这样的数字可以正确的被存储。

我们又多了两项验证的需求。首先，我们想要确保每一个商品具有唯一的标题。只需要在 `Product` model 中多一行代码即可实现。唯一性验证会确保保存的新商品的标题不会跟其他已存在行重复：

```ruby
validates :title, uniqueness: true
```

最后，我们需要验证输入的图片 URL 可用。我们使用 `format` 选项，通过一个正则表达式匹配区域的内容。现在，我们只检查结尾拓展符是 *.gif*，*.jpg* 或 *.png* 的 URL：

```ruby
validates :image_url, allow_blank: true, format: {
  with: %r{\.(gif|jpg|png)\Z}i,
  message: 'must be a URL for GIF, JPG or PNG image.'
}
```

上面的正则表达式会先匹配一个点号，然后匹配后续的三种格式。确保使用了竖线符号分割可选项，并且在点号和大写的 `Z` 之前使用了反斜线来转译。如果你需要复习一下正则表达式语法，可以去看一下 *第四章 正则表达式*。

请注意我们使用了 `allow_blank` 选项来避免在该区域为空时获得的大量错误信息。

以后我们可能会想要改变这个表单项，让使用者从一个可用的列表中选择图片，但是我们仍然想要保持验证，以避免恶意数据和脏数据被传入数据库。

因此，让我们多花几分钟加入下列验证检查：

  - 标题，描述和图片 URL 区域不能为空。
  - 价格需要是合法的数字并且不能小于 $0.01。
  - 标题需要在所有商品中唯一。
  - 图片 URL 需要是合法图片。

你更新后的 `Product` model 应该像下面这样：

```ruby
# TODO
```

又到了这个迭代的结尾，我们让客户再次使用这个应用，她显得更开心了。即使我们只花了几分钟，而且仅仅是增加了验证这种简单动作，也使得商品维护页面变得更稳固了。

## 迭代 B2：Models 的单元测试

Rails 框架的一个有趣的地方就是支持使用测试来保证应用的正确运行。正如你所看见的，从你使用 rails 命令创建一个新的应用开始，Rails 就已经开始为你生成一个基础测试用例。让我们进一步看看 module 子目录中已经有哪些：

```shell
  depot> ls test/models

```
`product_test.rb` 文件是由 Rails 创建的单元测试在 model 中我们最早使用`generate` 生成脚本。这是一个很好的开始， 但是 Rails 只能帮助我们这么多。让我们看看有哪些好的测试当我们在 Rails model 中使用 `test/models/product_test.rb` :

```shell
require 'test_helper'
```

```ruby
class ProductTest < ActiveSupport::TestCase
# test "the truth" do
# assert true
# end
end
```
生成的 `ProductTest` 是 `ActiveSupport::TestCase` 的一个子类，实际上 `ActiveSupport::TestCase` 也是 `MiniTest::Test` 的一个子类，类告诉我们 Rails 使用生成的测试用例是基于 Ruby 预先安装的 `MiniTest` 框架。这是一个很好的消息，这意味着如果我们已经用 `MiniTest` 测试来测试我们的 Ruby 程序（我们为什么不呢），在 Rails 应用中我们能创建很丰富的测试用例。如果你是 `MiniTest` 新手，不要担心，我们会慢慢来的。

在这个测试案例中，Rails 生成的单一注释测试叫做 `the truth`。`test...do`
语法看起来很奇怪，但是在 `ctiveSup-port::TestCase`是一个结合一个的类方法。
可选括号，和一个块定义的测试方法对你来说更简单。有时是一件很小的事却使所有变得不同。

这`assert`行在这个方法中是一个测试。这不是什么大问题，尽管所有的测试是测真就是真。
很明显这是一个占位符，一个打算被你的测试所代替的。


## 一个正真的单元测试

让我们去验证业务的正确性。首先，如果我们创建的产品不知道属性集合，我们期望它是无效的并且跟每个字段相关联。我们可以使用 `model` 中的`errors()``invalid`方法去看它是否验证这一点，并且我们可以使用 `any?()` 方法中的错误列表查看错误是否和一个特定的属性关联。

现在我们知道测试什么，我们需要知道怎样去告诉测试框架在我们`code` 是否`passes`或 `fails `。我们使用 `assertions`。断言方法是告诉测试框架什么是我们期望为真的。`assert`是一个简单的断言方法，它预期参数是真的。如果是这样就没有什么特别的事情发生。但，如果我们的预期参数是失败的，这个断言就失败了。这个测试框架将会输出一个信息并且停止执行这个测试方法中包含失败。在我们的示例中，空的`Product`模型是不允许通过测试。所以我们期望通过断言来表示它通不通过：

```ruby
assert product.invalid?
```

用以下代码代替测试的真：

```ruby
# rails6/depot_b/test/models/product_test.rb
test "product attributes must not be empty" do
  product = Product.new
  assert product.invalid?
  assert product.errors[:title].any?
  assert product.errors[:description].any?
  assert product.errors[:price].any?
  assert product.errors[:image_url].any?
end
```

我们可以通过 `rails test:modles`命令重新执行测试。当我们这样做，我们看到成功执行的测试：

```shell
depot> bin/rails test:models

# Running:
```

果然验证开始了，所有我们期望的都通过。

很显然，在这个点上我们能挖掘更深的练习和个别验证。

让我们看一下，有3种可能的测试。

首先，我们将核查验证价格的工作和我们的期望：

```ruby
#rails6/depot_c/test/models/product_test.rb
test "product price must be positive" do
  product = Product.new(title: "My Book Title",
  description: "yyy",
  image_url: "zzz.jpg")
  product.price = -1
  assert product.invalid?
  assert_equal ["must be greater than or equal to 0.01"],
  product.errors[:price]
  product.price = 0
  assert product.invalid?
  assert_equal ["must be greater than or equal to 0.01"],
  product.errors[:price]
  product.price = 1
  assert product.valid?
end
```

在这段代码中，我们证实了创建一个新的产品每次可以设置它的价格为-1，0或1，

