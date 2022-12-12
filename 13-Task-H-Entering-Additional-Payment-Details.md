客户对我们目前取得的成果很满意，但是等她体验了新的支付功能后有了一个疑问：用户要怎么输入支付详情？这是一个好问题，因为目前没法输入。实现这个需求需要点技巧，因为每一种支付类别都需要不同的详情。如果用户想以信用卡支付，他们需要输入卡号和过期日期。如果他们想以支票支付，我们需要支票号和账户号。而对于采购订单，我们需要采购订单号。

我们可以一次性把五个表单项全部堆在页面上，但是这会因为降低用户体验而立刻招致客户的强烈反对。那么我们是否可以通过选择的支付类型自动生成合适的表单项呢？动态改变 UI 的元素内容必然需要用到 JavaScript，但是这种需求要写的 JavaScript 会非常复杂。Rails 调用的 JavaScript 像是一个应用级 JavaScript，我们可以通过 Webpacker 来管理它们。Webpacker 可以处理大量复杂的初始设置，这样我们就可以主要关注如何努力提升客户——当然也包括用户——的体验。（回顾 *第一章，安装 Rails，on page 3*，那时用到的一些安装指令在本章依旧有用。）

## 迭代 H1：表单动态添加字段
我们需要一个动态表单、基于用户选择的 `pay_type` 来更改展示的字段。尽管我们可以通过 JQuery 胡拼乱凑，假如我们使用更新的 JavaScript 库，像 React，它会更加清晰。这也将形成一个固定的基础表格，以便我们后续增加新特性。

使用 JavaScript 库或者框架通常是困难的，因为它们需要配置的内容远比我们在 Rails 中看到的多。为了降低复杂性，Rails 引入了 Webpacker，它向 Webpack 提供了配置。Webpack 是一个管理我们所写 Javascript 代码的工具。注意它们的名字很相似，Webpacker 是一个 gem 包，它是 Rails 的一部分并且在 Rials APP 内部初始化 Webpack。

管理 JavaScript 是异常复杂的。通过使用 Webpack，我们能轻松地将我们的 JavaScript 代码放在若干不同的文件中，引入第三方的库（比如说 React），和使用 JavaScript 的不被浏览器支持的高级属性（例如：定义类的能力）。Webpack 把所有的 JavaScript 文件以及我们用到的第三方库编译到一个包中。因为这不仅仅只是我们视图中分布的少量 JavaScript，Rails 将其称之为类似应用的 Javascript。

尽管在 Rails 中我们可以直接使用 Webpack，配置 Webpack 是极度复杂的。它是高度定制化的、灵活的，意味着开发者必须做很多的决定才能运行起来。Webpacker 基本上是 Rails 团队决定的，并且将它打包成了一个 gem 包。Webpacker 的几乎所有功能就是配置 Webpack 和 React 以便它们能正常运行，从而让我们专注于写 JavaScript 代码，而不是配置工具。但 Webpack 是我们每天都用得上的 JavaScript 管理工具。

React 是一个快速生成动态用户界面的 JavaScript 视图库。我们会使用它来创建动态支付细节表单，Webpacker 确保配置启动尽可能的简单。接下来还有少量的准备工作需要做。

首先，我们通过 Webpacker 来安装 React。之后，我们用 React 渲染版本的 dropdown 替换现有的支付类型 dropdown，该版本将会演示所有改动的地方是如何组合在一起的。有了它，我们将增强 React 驱动的支付类型选择器，以显示我们想要的动态表单元素。

### 安装 React

Webpacker 能够帮助我们安装、配置一些常用的 JavaScript 框架，比如 Angular、Vue 及 React。由于 React 总体而言更加简单易学，同时也更加适合解决我们当前的问题，所以我们选择了 React。通过 `webpacker:install:react` 命令可以利用 Webpacker 初始化 React。

```shell
bin/rails webpacker:install:react
Copying react loader to ...config/webpack/loaders
create config/webpack/loaders/react.js
Copying .babelrc to app root directory
create .babelrc
Copying react example entry file to ...app/javascript/packs
create app/javascript/packs/hello_react.jsx
Installing all react dependencies
run ./bin/yarn add react react-dom babel-preset-react from "."
yarn add v0.20.3
[1/4] Resolving packages...
[2/4] Fetching packages...
[3/4] Linking dependencies...
warning "react-dom@15.4.2" has unmet peer dependency "react@^15.4.2".
[4/4] Building fresh packages...
success Saved lockfile.
success Saved 26 new dependencies.
«lots of output»
Done in 7.17s.
Webpacker now supports react.js
```

如果你曾使用过 Webpack 安装类似 React 的 JavaScript 框架，你就会感谢 Webpacker 为我们处理了其中大量的工作。如果你不曾有过类似的经验，那么请相信我，Webpacker 帮助我们节省了大量的时间，以及避免了许多不必要的麻烦。

同时 Webpacker 也会在 *app/javascript/packs/hello_react.jsx* 中创建一个 React 示例组件。现在暂时无须担心它到底有何作用。稍后，我们将通过该示例组件验证 React 是否正常安装和启用。示例组件将在我们的页面底部显示字符串 "Hello React!"，不过默认情况下该组件并没有激活。接下来，我们要想办法将示例组件加入视图，并平滑地将 Webpacker 集成至开发环境中。

### 为 Webpack 更新我们的开发环境

Webpacker 包含一个 helper 函数 `javascript_pack_tag()`，它接收的一个参数是 *app/javascript/packs* 目录下的一个文件名，最终效果是使这个文件的 JavaScript 加载到页面内。

Rails 没有一次性加载全部 JavaScript 的原因是为了避免出现性能问题。即使我们支付细节那部分代码不算复杂，但它仍然是用户需要下载的代码块。更何况这段代码并不是在应用的任何地方都会用到。如果只在需要的时候下载相应的代码，这会让我们的用户体验更快更好。

Webpacker 允许我们分别管理任意数量的 JavaScript 包。我们可以随时随处把 JavaScript 包加载到页面中。下面来看看要怎么做，我们在 *app/views/orders/new.html.erb* 的页面内加入 `javascript_pack_tag()` 的调用，把我们简单实现的 React 示例代码加入页面：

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

### 学习 React

上面已经验证了建立 Webpack 的可行性，不过我们还不知道如何继续后面的工作。*.jsx* 文件是什么东西？*app/javascript/packs/hello_react.jsx* 里奇怪的语法又是怎么回事？我们会用“什么是 React”以及“为什么使用它”来回答这些问题。

正如下面提到的，React 是 JavaScript 的一个框架。就像是我们之前使用的 *.erb* 文件，React 会动态渲染 HTML。但是与 ERB 不同的是，React 在浏览器中工作，并且执行速度很快。因为选择支付方式只会影响页面中的一小部分，使用 React 来渲染这一部分比起服务端渲染能更好的提高用户体验。

React 不只是一个可以调用些方便功能的函数的库。它实际上是一个拓展了 JavaScript 的小型框架，可以简化我们的工作——只要我们学会了如何使用扩展功能。我们使用时，创建一个动态的支付详情表单就会变得简单易懂易管理，感谢 Webpacker。

React 的核心概念是组件。一个组件就是一个 view，基于一些状态进行展示。当状态发生变化，view 会重新渲染。这样 view 就可以根据组件内的当前状态发生不同的改变。对我们来说，我们会追踪支付类型的变化，然后基于当前选择的支付类型动态渲染不同的 `input` 标签。

我们当然可以通过使用 React 的 JavaScript API 来完成上面工作。但是这样的代码会很复杂，难以阅读，难以维护。上面提到 React 是 JavaScript 的扩展，那么其扩展形式就是 JSX。JSX 允许你把 JavaScript 代码和 类-HTML 代码写在同一个文件中。第一眼看上去这种方式可能会有点奇怪，但是这对于实现组件来说十分方便。

React 为 JSX 提供了一个编译器，然后 Webpack 可以在其打包进程中使用这个编译器。接下来让我们学习 JSX 真正的写法，以及它是如何把我们现有的支付类型下拉选替换成 React 组件还不改变其表现形式的。



### 基于用户操作动态替换组件

为了监测纯 JavaScript 中的事件，我们会给 `select` 元素添加 `onchange` 属性，把它的值设置给我们想要执行的 JavaScript 代码。在 React 中也是以同样的方式运行，只有一点不同那就是 `onChange` 属性名（注意区别在于大写的 C）：

```jsx
// app/javascript/PayTypeSelector/index.jsx
import React from 'react'

class PayTypeSelector extends React.Component {
  render() {
    return (
      <div className="field">
        <label htmlFor="order_pay_type">Pay type</label>
        <select onChange={this.onPayTypeSelected} name="order[pay_type]">
          <option value="">Select a payment method</option>
          <option value="Check">Check</option>
          <option value="Credit card">Credit card</option>
          <option value="Purchase order">Purchase order</option>
        </select>
      </div>
    );
  }
}
```

要注意我们没有直接引用 `onChange` 的值而是使用一对花括号包裹起来。这是 JSX 的另一个特性也是实现动态渲染的必要部分。花括号允许我们插入 JavaScript，更像是 Ruby 中的 `#{...}` 或者像 ERB 中的 `<%= ... %>`。React 清楚重渲染 HTML 的时候在正确的地方引用值。

我们现在可以定义一个 `onPayTypeSelected()` 函数：

```jsx
// app/javascript/PayTypeSelector/index.jsx
import React from 'react'

class PayTypeSelector extends React.Component {
  onPayTypeSelected(event) {
    console.log(event.target.value);
  }
  render() {
    return (
      <div className="field">
        <label htmlFor="order_pay_type">Pay type</label>
        <select onChange={this.onPayTypeSelected} name="order[pay_type]">
          <option value="">Select a payment method</option>
          <option value="Check">Check</option>
          <option value="Credit card">Credit card</option>
          <option value="Purchase order">Purchase order</option>
        </select>
      </div>
    );
  }
}
```

这个实现声明了我们如何访问用户选择。`event` 参数传递了一个 React 合成事件，其内部有一个 `target` 属性是原生的 `DOMEventTarget`，`target` 内还有一个 `value` 属性其值是用户选择的支付类型。

如果你刷新浏览器页面，打开 JavaScript 控制台，然后选择一个不同的支付类型，你应该可以看到控制台打印了一些信息。下图展示了每次选择一项不同的支付类型会发生什么。

![](images/13/2.png)

那么这个新函数中我们做了什么？回想一下，一个 React 组件无非就是一个 view 和一堆状态；当状态变化了，view 就会调用组件的 `render()` 函数进行重新渲染。我们想要 view 在用户改变了支付类型时重新渲染，那么我们就需要获取当前选择的支付类型作为组件状态。

我们可以通过基类 `React.Component` 提供的 `setState()` 函数来实现：

```jsx
// app/javascript/PayTypeSelector/index.jsx
onPayTypeSelected(event) {
  this.setState({ selectedPayType: event.target.value });
}
```

令人惊讶的是这样还不能工作，因为 `this` 是 `undefined`。理解 JavaScript 中的 `this` 和 Ruby 中的 `self` 类似，因为它通常是作为当前实例对类的引用，就像 Ruby 中那样。但是“通常”并不意味着“总是”。

究其原因，是 JavaScript 的类和函数都是函数。当你在 JavaScript 中调用一个函数，很可能这个函数内部的 `this` 值发生了变化。当你调用一个类的实例对象中的方法时，这个方法就是一个函数，而它的 `this` 值是当前实例对象...但当方法的调用者变成一个事件监听时情况又会变得不同。





### 集成 Webpack 和 React

经过之前的扩展，应用开始变得复杂起来。但这是正常的，因为我们确实正在处理比以前更加复杂的开发工作。不过 webpack 的出现将帮助我们简化之前实现的复杂交互。如果没有 webpack 的参与，我们的工作开展将更加困难，同时还要做出大量的决定才能保证工作的继续进行，所以即使集成 webpack 需要做许多准备工作也是值得的。

> 不要存储或通过日志记录信用卡号
>
> 虽然我们并没有真正集成支付功能，但你可以通过阅读 *Noel Rappin. Take My Money (out of print). The Pragmatic Bookshelf, Raleigh, NC, 2017* 实现一个真正的支付功能。不过在集成支付功能时要避免将信用卡号存入数据库，因为这将引发你与客户之间的许多问题。
>
> 你可以通过在 *config/application* 中将 `:credit_card_number` 加入 `config.filter_parameters` 配置项中，避免将信用卡号记录。
>
> `config.filter_parameters += [ :credit_card_number ]`
webpack 是 Rails 的最佳实践之一。它的规范能够帮助我们避免一些不一致的开发行为，比如文件的放置位置，还有提供一些基础的机制，这样我们就能够将精力集中于开发的核心问题，而不需要太过关心边边角角的配置。即使你在学习本节前并不知晓 React，如今你也可以利用 React 构建一些相对复杂的功能。更重要的是，这些代码都待在合适的地方。

我们已经有段时间没有完整地运行过应用的测试。因为我们现在主要开发的是 JavaScript 代码，所以如果不在浏览器中执行应用就无法对这些代码进行测试。在更早版本的 Rails 中，开发者要实现上述测试行为就必须亲自引入额外的库。但 Rails 6 框架早已为你做好了一切准备工作。

### 我们刚刚做了什么

- 我们将静态的 `form_select` 替换为动态的表单组件，它能够根据用户的选择变化。
- 通过 Webpacker 提供和集成所有必须的 JavaScript 依赖，使浏览器能够及时实现动态变化。
- 我们使用 Capybara 和 ChromeDriver 进行系统集成测试。

### 自习天地

下列是一些你可以自己尝试的任务：

- check 并不是唯一的支付类型，对应的 routing number 也不是唯一需要新增或删除的动态字段。所以需要扩展系统测试，使其包含其他支付类型和对应的新增字段。
- 添加测试检测 Add to Cart 和 Empty Cart 按钮是否正确显示和隐藏购物车。
- 为 [Iteration F3: Highlighting Changes](https://github.com/Lhasa23/AWDR6/wiki/11-Task-F-Add-a-Dash-of-Ajax#%E8%BF%AD%E4%BB%A3-f3%E5%8F%98%E5%8C%96%E9%AB%98%E4%BA%AE) 的高亮功能添加测试。
