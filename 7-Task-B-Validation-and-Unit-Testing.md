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
validates :price, numericality: { greater_than_or_equal_to: 0.01 }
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
# app/models/product.rb

class Product < ApplicationRecord
  validates :title, :description, :image_url, presence: true
  validates :title, uniqueness: true
  validates :image_url, allow_blank: true, format: {
    with: %r{\.(gif|jpg|png)\z}i,
    message: 'must be a URL for GIF, JPG or PNG image.'
  }
  validates :price, numericality: { greater_than_or_equal_to: 0.01 }
end
```

又到了这个迭代的结尾，我们让客户再次使用这个应用，她显得更开心了。即使我们只花了几分钟，而且仅仅是增加了验证这种简单动作，也使得商品维护页面变得更稳固了。

## 迭代 B2：Models 的单元测试

Rails 框架的一个有趣的地方就是支持使用测试来保证应用的正确运行。正如你所看见的，从你使用 rails 命令创建一个新的应用开始，Rails 就已经开始为你生成一个基础测试用例。让我们进一步看看 models 子目录中已经有哪些：

```shell
depot> ls test/models
product_test.rb
```

`product_test.rb` 文件是使用 `generate` 脚本自动生成的单元测试。这是一个很好的开始，但是 Rails 只能帮助我们这么多。让我们看看当我们创建这个 model 时 Rails 在 *test/models/product_test.rb* 中生成的测试代码:

```ruby
# test/models/product_test.rb
require 'test_helper'

class ProductTest < ActiveSupport::TestCase
  # test "the truth" do
  # assert true
  # end
end
```

生成的 `ProductTest` 是 `ActiveSupport::TestCase` 的一个子类，实际上 `ActiveSupport::TestCase` 也是 `MiniTest::Test` 的一个子类，Rails 生成的测试是基于 Ruby 预先安装的 `MiniTest` 框架。这是一个好消息，这意味着如果我们已经用 `MiniTest` 来测试 Ruby 程序（我们为什么不呢），也就是说我们能基于 MiniTet 测试 Rails 应用。如果你是 `MiniTest` 新手，不要担心，我们会慢慢来的。

在这个测试案例中，Rails 生成的一个被注释的测试叫做 `"the truth"`。第一次看到 `test...do`
语法可能会觉得奇怪，`test` 是 `ActiveSupport::TestCase` 中的一个类方法，
参数括号可选，后续的一个代码块定义了最小的测试方法可以让你上手更简单。有时一件很小的事能带来很大的改变。

这个方法中的 `assert` 行是一个测试。但这不是一个完整的测试，因为它所做的所有事只不过是测 `true` 是 true。
很明显这是一个占位符，你将用你的测试替代它。


### 一个真正的单元测试

让我们去验证业务的正确性。首先，如果我们创建的产品没有任何属性，我们期望它是无效的并且为每个字段抛出错误。我们可以使用 model 中的 `errors()` 和 `invalid?()` 方法来验证，并且我们可以使用 `any?()` 方法中的错误列表查看错误是否和一个特定的属性关联。

现在我们知道测试什么，我们还需要知道怎样去告诉测试框架在我们的代码是通过还是失败。我们使用 *assertions*。断言方法是告诉测试框架我们期望什么是真的。一个最简单的断言是 `assert()` 方法，它预期参数是 `true`。如果是真就没有什么特别的事情发生。然而，如果 `assert()` 的参数是 `false`，这个断言就失败了。测试框架将会输出一个信息并且停止执行这个测试方法并抛出失败。在我们的示例中，空的 `Product` model 是不允许通过测试的。所以我们期望通过断言来表示它通不通过：

```ruby
assert product.invalid?
```

用下面的代码代替 `the truth`：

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

Finished in 0.021068s, 47.4654 runs/s, 237.3268 assertions/s.
1 runs, 5 assertions, 0 failures, 0 erro
```

果然验证开始了，我们的所有断言都通过。

很显然，在这个点上我们能挖掘得更深同时练习个别验证。让我们看一下，有3种可能的测试。

首先，我们将验证价格的工作方式是否和我们的期望一样：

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

在这段代码中，我们创建了一个新的产品，每次可以设置它的价格为 -1，0 或 +1，然后每次验证这个产品。如果我们的 model 是可用的，那么前两条测试用例是无效的，并且我们期望我们验证的报错信息关联着 price 属性。

最后一个测试用例是通过的，所以我们断言这个 `model`现在是有效的。（有些人会把这个3个测试分开为3个不同的测试 `model` --这个更合理）

接下来，我们的测试将证实图片 `URL` 后缀为 *.gif*，*.jpg* 或 *.png*：

```ruby

def new_product(image_url)
Product.new(title: "My Book Title",
            description: "yyy",
            price: 1,
            image_url: image_url)
end

test "image url" do
  ok = %w{ fred.gif fred.jpg fred.png fred.jpg fred.jpg
           http://a.b.c/x/y/z/fred.gif }
  bad = %w{ fred.doc fred.gif/more fred.gif.more }
  ok.each do |image_url|
    assert new_product(image_url).valid?,
           "#{image_url} shouldn't be invalid"
  end
  bad.each do |image_url|
    assert new_product(image_url).invalid?,
           "#{image_url} shouldn't be valid"
  end
end
```

上面例子中我们融入了多个知识点。通过两个循环完成了 9 个测试，其中一个循环检测可通过验证的数据，另一个循环则相反。同时，我们还将两个循环都使用到的 `new_product` 逻辑提取为方法。

你应该已经注意到，我们在调用 `assert` 方法时传入了其他参数。所有的测试断言方法都可在所有入参末尾加上一个字符串参数（此参数非必填）。当断言失败，此参数将作为报错信息输出，这对于定位错误十分有帮助。

在 model 中我们还编写了一个关于商品标题唯一性的校验。我们需要将商品数据存入数据库进行验证。

一种方式是在测试中创建一个 Product 并将其保存，然后再创建另一个拥有相同 title 的 Product，并且也将其保存。虽然这是一种可行的测试方式，但我们还可以尝试更加简便的方法——Rails fixtures。

### 测试 Fixtures

在测试领域中，一个 fixture 就是一种运行测试的环境。例如，如果你需要测试一块电路板时，可以通过 fixture 为电路板提供电源和测试功能模块的输入数据。

以此类推，在 Rails 中，fixture 是一种初始化测试数据的规范。比如，我们打算确保每次测试运行前都已准备好 `products` 表相关的数据，只需要将相应的数据放置于 fixture 中，余下的工作便由 Rails 处理。

我们可以在 `text/fixture` 路径下存放 fixture 数据，这些数据按 YAML 格式编写。每个 fixture 文件存放一种 model 的数据，所以 fixture 文件的命名也与此相关。fixture 文件的名字必须与数据库表名对应。当需要为测试准备 model `Product` 的数据时，我们只需要在 `products.yml` 文件中编写即可。

当我们初次创建 model 时，Rails 已经创建了对应的 fixture 文件，如下：

```yml
# test/fixtures/products.yml

# Read about fixtures at
# https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  title: MyString
  description: MyText
  image_url: MyString
  price: 9.99
two:
  title: MyString
  description: MyText
  image_url: MyString
  price: 9.99
```

fixture 文件中有我们计划添加至数据库的每一条数据，并且每条数据都会被赋予一个对应的名字。在上例 fixture 文件中，两条数据分别被命名为 `one` 和 `two`。数据的名字对于数据库没有任何意义，但在测试代码中便可以通过简洁的名称直接使用对应数据，这给我们编写代码提供极大的便利。我们可以在 Rails 生成的集成测试中看见它们是如何被使用的。

> David 的经验
>
> **为 Fixture 取一个好名字**
>
> 我们希望 fixture 的名字如同变量名一样尽量做到见名知意。一个好名字可以让测试代码更具可读性，比如 `product(:valid_order_for_fred)` 可以清晰表示 Fred 有效订单相关的商品。这样的测试代码可以让测试更加清晰，而不是需要查阅 `p1` 或 `order4` 的具体数据后才能了解当前测试的内容。所以对于 fixture 来说最重要的事是为它取一个好名字，不如从现在开始就养成良好习惯吧。
>
> 不过我们要如何才能为 fixture 取出像 `valid_order_for_fred` 这样能够见名知意的好名字呢？你可以选用容易与对应规则产生联想的、自然顺畅的名字。比如，不使用 `order1` 而是使用 `christmas_order`，不使用 `customer1` 而是使用 `fred`。当你为 fixture 都挑选了良好的名字时，一个良好的用户故事也就顺理成章。例如，`fred` 先使用了 `invalid_credit_card` 支付他的 `christmas_order`，接着用 `valid_credit_card` 支付，最后选择将商品快递至 `aunt_mary` 家。
>
> 为 fixture 取容易理解的名字是编写好用户故事的基础。

在 fixture 的每条数据中，你都可以看见一串有缩进的键值对。就像 `config/database.yml` 文件中一样，缩进必须使用空格符而不是 tab，并且同一条数据的信息应该拥有相同的缩进。当你修改 fixture 文件时需要确保每条数据的字段名都是正确的，如果出现与数据库不匹配的字段名可能产生棘手的问题。

fixture 中的数据会在测试中被使用。实际上，如果你此时运行命令 `bin/rails test` 将会出现如下错误信息：

```text
Error:
ProductsControllerTest#test_should_get_index:
ActionView::Template::Error: The asset "MyString" is not present in
the asset pipeline
```

因为我们在 product 的 index 页面添加的 `image_tag`（`image_tag()` 是一个 Rails 的 helper 方法，它最终会生成 HTML 的 `<img>` 标签），但 Rails 无法找到 `MyString` 对应的图片，所以会出现上述错误。现在我们可以定位导致错误的 fixture 数据，并且添加更多的数据对 `Product` model 进行测试。

```yml
# test/fixtures/products.yml

# Read about fixtures at
# https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  title: MyString1
  description: MyText
  image_url: lorem.jpg
  price: 9.99

two:
  title: MyString2
  description: MyText
  image_url: lorem.jpg
  price: 9.99

ruby:
  title: Programming Ruby 1.9
  description:
    Ruby is the fastest growing and most exciting dynamic
    language out there. If you need to get working programs
  delivered fast, you should add Ruby to your toolbox.
  price: 49.50
  image_url: ruby.jpg
```

注意 `image_url` 对应的图片必须存在，测试才会成功。只要运行测试的时候它们在 `app/assets/images` 中即可。

如今我们已经拥有了一个 fixture 文件，我们希望 Rails 在运行单元测试时将这些数据加载至 `products` 表中。实际上 Rails 已经实现了这项功能（这是约定大于配置的优势），不过你也可以在测试中指定要加载的 fixture 文件。

```ruby
class ProductTest < ActiveSupport::TestCase
  fixtures :products
  #...
end
```

在每个测试用例运行前，`fixtures()` 将直接加载 model 名对应的 fixture 文件，并将数据插入对应的数据库表中，同时这也意味着 `products` 表每次都会被清空。

在 Rails 生成 scaffolding 时并没有在测试中指定 fixture，这是因为运行测试时它会加载所有的 fixture 文件。因为 Rails 的默认配置符合常规需求，所以你不需要做出任何修改。约定大于配置的习惯为我们省去了许多的不必要配置。

目前为止，我们都是基于开发环境的数据库运行程序。当运行测试时，我们需要为它准备一个专门的测试环境数据库。如果你查阅过 `config/database.yml` 文件，Rails 在其中提供了三种不同环境的数据库。

- `db/development.sqlite3` 是开发环境的数据库，所有开发工作都是基于它进行。
- `db/test.sqlite3` 是测试环境的数据库。
- `db/production.sqlite3` 是生产环境的数据库。当你将应用发布至线上时程序将基于此数据库运行。

在运行 `bin/rails test` 命令时，每个测试方法运行前都会将数据库表初始化，并将 fixture 中的数据插入对应表中，不过也可以通过 `bin/rails db:test:prepare` 专门运行准备测试数据的环节。

#### 运用 Fixture 数据

之前的章节已经描述了如何获取数据库中的 fixture 数据，现在我们需要在测试中实践一番。

通常我们可以通过 model 的中查询方式读取数据，不过 Rails 为 fixture 数据的读取提供了更加便利的方式。Rails 会定义一些与 fixture 文件名同名的方法，通过这些方法可以读取含有 fixture 数据的 model 对象。在调用此类方法时，只需要提供 YAML 中数据的名字即可。

在商品数据的例子中，调用 `products(:ruby)` 将返回包含 fixture 数据的 `Product` model 对象。接着，我们可以尝试编写验证商品名是否唯一的测试用例：

```ruby
# test/models/product_test.rb

test "product is not valid without a unique title" do
  product = Product.new(title: products(:ruby).title,
                        description: "yyy",
                        price: 1,
                        image_url: "fred.gif")
  assert product.invalid?
  assert_equal ["has already been taken"], product.errors[:title]
end
```

此测试假设已经数据库中已经存在了与 `:ruby` 相同标题的商品，通过 `products(:ruby)` 可以读取数据库中指定的数据。

接着我们创建了一个 `Product` model，并且使它的名称与商品 `:ruby` 的名称相同。在测试的最后我们断言，当试图保存它时将会失败，并且 `title` 属性会包含相应的错误信息。

如果你不希望通过硬编码的方式匹配错误信息，也可以通过预先配置的错误信息表的数据匹配。

```ruby
# test/models/product_test.rb

test "product is not valid without a unique title - i18n" do
  product = Product.new(title: products(:ruby).title,
                        description: "yyy",
                        price: 1,
                        image_url: "fred.gif")
  assert product.invalid?
  assert_equal [I18n.translate('errors.messages.taken')],
  product.errors[:title]
end
```

我们会 16 章详细讨论 `I18n` 方法。在进入下一步前请先再次运行你的测试。

```shell
bin/rails test
```

这次我们会看到 `test/controllers/product_controller_test.rb` 有两个失败的测试，分别在 `should create product` 和 `should update product` 测试用例中。很显然，肯定是我们做了某些修改导致商品的创建和更新失败。当我们为 `Product` 添加了验证后，没有对测试同步修改，导致如今的测试失效。

当前测试失败的信息并不能让我们定位错误，但可以根据 `should create product` 的失败在 controller 的 `create()` 方法中通过 `puts()` 方法打印更有帮助的信息。

```ruby
def create
  @product = Product.new(product_params)

  respond_to do |format|
    if @product.save
      format.html { redirect_to @product,
        notice: 'Product was successfully created.' }
      format.json { render :show, status: :created,
        location: @product }
    else
      puts @product.errors.full_messages
      format.html { render :new }
      format.json { render json: @product.errors,
        status: :unprocessable_entity }
    end
  end
end
```

当我们再次运行创建商品的测试用例，将看见如下的错误信息：

```shell
> bin/rails test test/controllers/products_controller_test.rb:19
# Running:

Title has already been taken
F

Failure:
ProductsControllerTest#test_should_create_product [«path to test»]
"Product.count" didn't change by 1.
Expected: 3
  Actual: 2

bin/rails test test/controllers/products_controller_test.rb:18

Finished in 0.427810s, 2.3375 runs/s, 2.3375 assertions/s.
1 runs, 1 assertions, 1 failures, 0 errors, 0 skips
```

之前我们添加的 `puts()` 方法输出了验证的错误信息——"Title has already been taken." 也就是说，测试中在创建已经存在的商品。所以在测试中，我们可以使用随机的商品名称创建商品，避免与 fixture 中已经存在的商品名称相同。接下来我们要在 `setup()` 中创建随机标题：

```ruby
# test/controllers/products_controller_test.rb

require 'test_helper'
class ProductsControllerTest < ActionDispatch::IntegrationTest
  setup do
    @product = products(:one)
    @title = "The Great Book #{rand(1000)}"
  end
end
```

接着在测试中使用随机商品名称将 `@product.title` 替换。

```ruby
# test/controllers/products_controller_test.rb

test "should create product" do
  assert_difference('Product.count') do

    post products_url, params: {
      product: {
        description: @product.description,
        image_url: @product.image_url,
        price: @product.price,
        title: @title,
      }
    }
  end

  assert_redirected_to product_url(Product.last)
end

test "should update product" do
  patch product_url(@product), params: {
    product: {
      description: @product.description,
      image_url: @product.image_url,
      price: @product.price,
      title: @title,
    }
  }

  assert_redirected_to product_url(@product)
end
```

修改完成后再次运行测试，我们会发现测试都正常通过。

为新增的功能添加测试会让我们对接下来的开发更有信心。目前 product 在一个 model，一组 views，一个 controller 及一些单元测试，它将为我们创建应用打下良好的基础。

### 我们刚刚做了什么

在十几行代码中，我们为生成的代码增加了验证：

- 我们确保了必填区域。
- 我们确保了价格区域必须是数字并且最小价格是 1 分钱。
- 我们确保了商品名是唯一的。
- 我们确保了图片要匹配特定格式。
- 我们增加了 Rails 提供的单元测试，既是为了符合我们加入 model 中的限制条件，也是为了验证我们新增加的代码。

我们向客户展示了现在的系统，尽管她也表示了现在的系统已经像那么回事也足够管理员来使用，但她也说这个系统她自己用起来都没那么舒服，更不用说她的客户了。很明显，下一个迭代我们会聚焦于用户界面。

### 自习天地

这里有一些你可以自己练习的东西：

- 如果你使用了 Git，那么现在就是一次提交 commit 的好机会。首先可以使用 `git status` 命令来查看你修改过的文件：

```shell
depot> git status
# On branch master
# Changes not staged for commit:
# (use "git add <file>..." to update what will be committed)
# (use "git checkout -- <file>..." to discard changes
# in working directory)
#
# modified: app/models/product.rb
# modified: test/fixtures/products.yml
# modified: test/controllers/products_controller_test.rb
# modified: test/models/product_test.rb
# no changes added to commit (use "git add" and/or "git commit -a")
```

目前为止我们只对已经存在的文件进行了修改，没有新增任何新文件，你可以组合使用 `git add` 和 `git commit` 命令，组合方法是简单的使用一条 `git commit` 命令然后加入 `-a` 选项：

```shell
depot> git commit -a -m "Validation"
```

完成之后，我们可以放心的对代码任意操作，因为我们可以在任何时候使用一条 `git checkout` 命令回到现在这个提交状态。

- `:length` 验证选项会检查一个 model 的属性的长度。添加这一验证到 `Product` model 来检查商品名至少需要十个字符。
- 通过我们加入的一条验证来改变错误提示信息。
