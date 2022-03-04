总而言之，上面的迭代都是成功的。我们收集了客户的初始需求，动手罗列出了基本工作流，解决了第一次数据通信，最后把 Depot 应用的管理页面组合到一起。这些工作并没有用到多少代码。同时我们还加入了一个小小的但还在持续完善的测试模块。

这些迭代的结果让我们有底气继续开始下一个任务。我们与客户探讨了开发的优先级，她说她更愿意首先站在买家的角度看待应用。 所以我们下一个任务将是展示商品目录。

站在开发者的角度这个要求也很合理。我们已经将产品信息安全的存入数据库里，现在确实需要将它们直接展示出来。这也将给我们后续开发购物车部分提供基础思路。

我们也该借鉴之前在产品任务管理过程中所做的工作。目录展示是更加豪华的产品列表。

最终，我们也需要同步的为 model 加入单元测试，以及为 controller 加入功能性测试。

### 迭代 C2: 创建一个目录列表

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
#depot/config/routes.rb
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


### 迭代C2：添加页面布局
典型的网站往往有着相似的布局，设计师创建了放置内容的标准模板。需要做的工作是修改布局页面，装饰所有的商品页面。

到目前为止， 对名为 *application.html.erb* 的文件只做了较小的更改：在迭代A2中添加了一个类。因为这个文件作用于所有不提供布局的view和controller，所以能通过编辑此文件提升整个网站的外观和质感。尽管设计师最终设计的是独立的部分，通过在布局页面中放置占位符，实时修改占位符内容即可提升开发体验。

更新文件并定义一个横幅和一个侧边栏。

```erb
<!-- 插入代码 -->
```

