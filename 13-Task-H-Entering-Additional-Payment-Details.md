客户对我们目前取得的成果很满意，但是等她体验了新的支付功能后有了一个疑问：用户要怎么输入支付详情？这是一个好问题，因为目前没法输入。实现这个需求需要点技巧，因为每一种支付类别都需要不同的详情。如果用户想以信用卡支付，他们需要输入卡号和过期日期。如果他们想以支票支付，我们需要支票号和账户号。而对于采购订单，我们需要采购订单号。

我们可以一次性把五个表单项全部堆在页面上，但是这立刻会因为低用户体验而招致客户的强烈反对。那么我们是否可以通过选择的支付类型自动生成合适的表单项呢？动态改变 UI 的元素内容必然需要用到 JavaScript，但是这种需求要写的 JavaScript 会非常复杂。Rails 调用的 JavaScript 像是一个应用级 JavaScript，我们可以通过 Webpacker 来管理它们。Webpacker 可以处理大量复杂的初始设置，这样我们就可以主要关注如何努力提升客户——当然也包括用户——的体验。（回顾 *第一章，安装 Rails，on page 3*，那时用到的一些安装指令在本章依旧有用。）


### 为 Webpack 更新我们的开发环境

Webpacker 包含一个 helper 函数 `javascript_pack_tag()`，它接收的一个参数是 *app/javascript/packs* 目录下的一个文件名，最终效果是使这个文件的 JavaScript 加载到页面内。

Rails 不是简单加载全部 JavaScript 的原因是，你可能不想担心隐含的性能问题。即使我们支付细节那部分代码不算复杂，但它仍然是用户需要下载的代码块。更何况这段代码并不是在应用的任何地方都会用到。如果只在需要的时候下载相应的代码，这会让我们的用户体验更快更好。

Webpacker 允许我们分别管理任意数量的 JavaScript 包。我们可以随时随处把 JavaScript 包加载到页面中。下面来看看要怎么做，我们在 *app/views/orders/new.html.erb* 的页面内加入 `javasript_pack_tag()` 的调用，把我们简单实现的 React 示例代码加入页面：

```erb
<!-- app/views/orders/new.html.erb -->
<section class="depot_form">
  <h1>Please Enter Your Details</h1>
  <%= render 'form', order: @order %>
</section>

<%= javascript_pack_tag("hello_react") %>
```

如果我们向购物车中加入一些商品，然后导航到结算页面，你应该能看到 `"Hello React!"` 展示在页面底部，如下图所示：

![](images/13/1.png)

这就验证了应用使用 Webpack 的可行性（一个比较好的实践是，在写代码之前我们最好能意识到某个模块的引入可能引发错误）。现在我们可以开始开发功能了。我们需要用 React 来替换掉现在的下拉选择框。为了做到这一点我们需要稍微转移一点注意力去学习一点 React。

### 学习恰当的 React

上面已经验证了建立 Webpack 的可行性，不过我们还不知道如何继续后面的工作。*.jsx* 文件是什么东西？*app/javascript/packs/hello_react.jsx* 里奇怪的语法又是怎么回事？我们会用什么是 React 以及为什么使用它来回答这些问题。

正如下面提到的，
