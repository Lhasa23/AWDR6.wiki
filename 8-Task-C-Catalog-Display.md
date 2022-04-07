总而言之，上面的迭代都是成功的。我们收集了客户的初始需求，动手罗列出了基本工作流，解决了第一次数据通信，最后把 Depot 应用的管理页面组合到一起。这些工作并没有用到多少代码。同时我们还加入了一个小小的但还在持续完善的测试模块。

这些迭代的结果让我们有底气继续开始下一个任务。我们与客户探讨了开发的优先级，她说她更愿意首先站在买家的角度看待应用。 所以我们下一个任务将是展示商品目录。

站在开发者的角度这个要求也很合理。我们已经将产品信息安全的存入数据库里，现在确实需要将它们直接展示出来。这也将给我们后续开发购物车部分提供基础思路。

我们也该借鉴之前在产品任务管理过程中所做的工作。目录展示是更加豪华的产品列表。

最终，我们也需要同步的为 model 加入单元测试，以及为 controller 加入功能性测试。

## 迭代 C1: 创建一个目录列表

我们已经创建了 products controller，以便于卖家来管理 Depot 应用。现在也是时候创建第二个 controller，提供针对买家的交互。我们把这个 controller 取名为 `Store`：

```shell
depot> bin/rails generate controller Store index
  create app/controllers/store_controller.rb
  route get 'store/index'
  invoke erb
  create app/views/store
  create app/views/store/index.html.erb
  invoke test_unit
  create test/controllers/store_controller_test.rb
  invoke helper
  create app/helpers/store_helper.rb
  invoke test_unit
  invoke assets
  invoke scss
  create app/assets/stylesheets/store.scss
```

在前面的章节中，我们使用 `generate` 命令创建 controller 时也生成了与其关联的 scaffolding 来管理 products。这里我们再次使用这条命令创建一个 controller（`StoreController` 类在 *store_controller.rb* 文件中），这个 controller 只包含一个 action 函数，`index()`。

这时所有事情都随着上面那条命令的成功而被设置好了，不信的话可以访问 [http://localhost:3000/store/index](http://localhost:3000/store/index)，但是我们可以做的更好。首先简化一下 URL 来让买家通过根路径就能访问到这个页面。我们在 *config/routes.rb* 文件中完成这个配置：

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root 'sotre#index', as: 'store_index'
  resources :products
  # For details on the DSL available within this file, see
  # https://guides.rubyonrails.org/routing.html
end
```

我们已经将 `get 'store/index'` 这一行替换为了一个定义根路径的函数调用，随后我们加了可选参数 `as: 'store_index'`。后者会告知 Rails 来创建 `store_index_path` 以及 `store_index_url` 两个访问函数，让我们的现有代码——以及测试！——能够正常工作。现在我们访问 [http://localhost:3000/](http://localhost:3000/)，可以看到如下截图。

![](images/8/8-1.png)

虽然这个改动没什么大用处，但是至少我们学习到了系统的每一部分是如何奇怪且正确的组合起来。再不济我们也能学到如何寻找模板文件然后优化这个页面。

让我们从把数据库中的全部商品用列表展示出来开始。虽然我们都清楚要想实现数据变成目录列表，最终我们会做很多未知的事情，但我们还是一点点来做吧。

我们应该将商品列表从数据库中取出来，然后使这些数据可用于代码并最终在视图上展示成一个表格。这意味着我们必须改变 *store_controller.rb* 文件中的 `index()` 函数。编程是在抽象的层面上进行的，所以我们先假设可以向 model 请求商品数据列表：

```ruby
# app/controllers/store_controller.rb
class StoreController < ApplicationController
  def index
    @products = Product.order(:title)
  end
end
```

我们向客户询问她对展示成列表的商品是否有偏爱的排序规则，然后我们共同决定先使用按字母顺序排序来看看效果如何。我们通过在代码中加入 `order(:title)` 的函数调用来请求 `Product` model。

现在我们需要写 view 层的模板。修改 *app/views/store* 文件中的 *index.html.erb* 文件。（要记住 view 的文件路径名是由 controller 名 [*store*] 以及 action 名 [*index*] 组成。*.html.erb* 意思是一个 ERB 模板被处理成一个 HTML。）

```erb
<%# app/views/store/index.html.erb %>
<%# TODO %>
```

注意 `sanitize()` 函数对商品描述的使用。这允许我们安全的为描述添加样式，让它更加吸引客户的兴趣。

我们也使用了 helper 函数 `image_tag()`。它会生成一个 HTML `<img>` 标签，函数的参数传递图片源。

下一步我们加入样式，就像是我们在 *迭代A2* 中所做的一样，我们设置好了配置来使得 StoreController 生成的页面 `store` 的类名之下：

```scss
// Place all the styles related to the Store controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: https://sass-lang.com/
// TODO
// TODO
```

刷新页面后我们看到的商品展示列表将如下截图所示。这个页面还是很基础，而且好像少了什么东西。客户走进来跟我们一起思考缺了什么内容，然后她指出她还愿意看到一个好看的横幅以及一个侧边栏。

![catalog list](./images/8/8-2.png)

在真实开发过程中，我们可能需要设计师来参与设计。但是程序网页设计师不知道去哪里的海滩度假了并且近些年都不会回来，所以我们先在这放置一些占位符。现在是时候开始下一次迭代了。

## 迭代 C2：添加页面布局
典型的网站往往有着相似的布局，设计师创建了放置内容的标准模板。需要做的工作是修改布局页面，装饰所有的商品页面。

到目前为止， 对名为 *application.html.erb* 的文件只做了较小的更改：在迭代A2中添加了一个类。因为这个文件作用于所有不提供布局的view和controller，所以能通过编辑此文件提升整个网站的外观和质感。尽管设计师最终设计的是独立的部分，通过在布局页面中放置占位符，实时修改占位符内容即可提升开发体验。

更新文件并定义一个横幅和一个侧边栏。

```erb
<!-- 插入代码 -->
```

## 迭代 C3: 使用 helper 方法格式化价格

通过 Ruby 的 `sprintf()` 方法可以格式化价格，我们可以选择直接在 view 中使用此方法，如下：

```erb
<%= sprintf("$%0.02f", product.price) %>
```

虽然上述方式也实现了功能，但我们在 view 中混入了关于货币格式化的逻辑。如果后续我们想在多个地方展示商品的价格，或者对价格显示国际化，维护相应的逻辑将困难重重。

其实我们可以使用 helper 方法格式化价格，Rails 的 `number_to_currency()` 就是一个合适的方法。

在 view 中我们只需要将此方法作为普通方法调用即可，如下：

```erb
<!-- views/store/index.html.erb -->

<div class="price">
  <%= number_to_currency(product.price) %>
</div>
```

当我们刷新页面后，将会如下图一样更加友好地显示价格。

![](images/8/8-4.png)

尽管界面看起来已经很不错了，但我们还有未完成之事，比如应该为这些新功能添加测试，特别是在为 model 添加了业务逻辑之后。

## 迭代 C4: controller 的功能测试

根据当前的开发情况，在我们编写新测试之前需要确认原先的测试没有被破坏。要谨记在为 model 添加验证逻辑后，我们会再次运行测试保证没有问题。

现在一切准备妥当，虽然我们添加了许多功能，但并没有破坏已有的业务，不过还是需要为新功能添加测试。

测试 model 使用单元测试即可，因为我们只需要比较测试相应方法后的结果是否符合期望。但 controller 涉及一次服务的请求和响应，所以需要使用 **functional test（功能测试）** 验证 model、view 和 controller 能够正常协作。请不要忧虑，因为 Rails 已经为你准备好了一切。

我们先看看 Rails 生成的功能测试：

```ruby
# test/controllers/store_controller_test.rb

require 'test_helper'

class StoreControllerTest < ActionDispatch::IntegrationTest
  test "should get index" do
    get store_index_url
    assert_response :success
  end
end
```

`should get index` 请求了 store_index_url，并且断言这是一个成功的响应。这作为一个功能测试的开始已经足够，但我们还想验证响应中是否包含对应的 layout、商品信息及数字是否格式化。让我们看看下面的代码。

```ruby
# test/controllers/store_controller_test.rb

require 'test_helper'

class StoreControllerTest < ActionDispatch::IntegrationTest
  test "should get index" do
    get store_index_url
    assert_response :success
    assert_select 'nav.side_nav a', minimum: 4
    assert_select 'main ul.catalog li', 3
    assert_select 'h2', 'Programming Ruby 1.9'
    assert_select '.price', /\$[,\d]+\.\d\d/
  end
end
```

我们添加的这四行代码将验证请求返回的 HTML 内容，它们使用 CSS 选择器相同的表示方式。回顾一下，以一个井号（#） 开头的选择器会匹配 `id` 属性；以一个句点（.）开头的选择器会匹配 class 属性；没有前缀的选择器会匹配元素名称。

所以第一个 select 断言会查找一个元素，这个元素是由 class 为 `side_nav` 的 `nav` 元素包含的 `a` 元素。这个测试验证了选择器命中的元素至少是 4 个。`assert_select()` 是一个十分强大的方法，不是吗？

接下来的 3 行断言验证了展示的商品信息。这 3 行代码中的第一行验证了 `mian` 元素中 class 为 `catalog` 的 `ul` 包含了 3 个 `li` 元素。下一行断言验证了 `h2` 元素应该包含之前保存的 Ruby 书籍标题。最后一个断言验证了价格的格式是否正确。这些断言都是基于编写在 fixtures 中的测试数据：

```yml
# test/fixtures/products.yml

# Read about fixtures at
# https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  title: MyString
  description: MyText
  image_url: lorem.jpg
  price: 9.99

two:
  title: MyString
  description: MyText
  image_url: lorem.jpg
  price: 9.99

ruby:
  title:       Programming Ruby 1.9
  description:
    Ruby is the fastest growing and most exciting dynamic
    language out there.  If you need to get working programs
    delivered fast, you should add Ruby to your toolbox.
  price:       49.50
  image_url:   ruby.jpg
```
