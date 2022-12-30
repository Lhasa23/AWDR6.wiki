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


### 创建 React-Powered Dropdown

了解了如何使用 React 和 Webpack，我们将使用 React 渲染的 dropdown 组件替换已有的 Rails 渲染的支付类型 dropdown 组件。它需要分三步来实现：
- 创建一个新的名叫的 *pay_type* 的 pack，它是我们实现的根（文件）
- 创建 `PayTypeSelector`，它会被我们用来替换已有的支付类型 dropdown
- 通过 `javascript_pack_tag()` 和一小段标记（React 可以 hook 的代码）将组件引入到 checkout 视图中并渲染组件

这并不会改变我们的应用行为，但它会允许我们了解改动的部分以及理解它们的工作原理。

#### 创建新 pack

正如我们提到的，packs 在 *app/javascript/packs* 目录下，所以我们将创建一个新的 pack *app/javascript/packs/pay_type.jsx*。文件里面的代码并不是一个 React 组件，只有几行代码--引入我们写的 React 组件。

最直接的实现方式，就是定位到元素的 DOM 节点，然后使用 `React.render()` 将组件渲染到对应的 DOM 元素上。我们先看看代码，然后逐行解析每一行做了什么：

```jsx
// app/javascript/packs/pay_type.jsx
import React from 'react' // ❶
import ReactDOM from 'react-dom' // ❷
import PayTypeSelector from 'PayTypeSelector' // ❸
document.addEventListener('turbolinks:load', function() { // ❹
  var element = document.getElementById("pay-type-component"); // ❺
  ReactDOM.render(<PayTypeSelector />, element);  // ❻
});
```

如果没有很多的 JavaScript 编码经验，或者不了解最新的 JavaScript 语言高级特性，这个文件中的许多代码会看起来陌生。让我们来逐行分解。

❶ 这是我们引用 React 的方式。`import` 像 Ruby 中的 `require()` 一样：它允许我们访问其他文件中的代码。尽管它是 JavaScript 语言的正式标准之一，但浏览器不支持它。编译代码的时候，Webpack 为我们提供了一种实现。当处理到这一行时，它会尝试在配置的诸多路径之一去查找名叫 react.js 的文件（我们后续将了解更多）。

❷ 它引入了 ReactDOM 对象，它有我们需要用到 `render()` 方法，用来渲染我们引入的组件。

❸ 在这，我们引入 `PayTypeSelector`，它是我们接下来要做的组件。当我们实际上构建这个组件，我们会解释 Webpack 是如何知道在哪去找到这些代码的。现在这行代码最重要的事就是名字 `PayTypeSelector`--稍后我们会在文件中用到它。

❹ 它使用了 `document` 提供的标准函数 `addEventListener()`， 来确保代码在DOM加载完成之后执行。请注意，我们没有使用更标准的 `DOMContentLoaded` 事件。

由于 Turbolink 的工作机制，当页面重新加载时，`DOMContentLoaded` 事件不是每次都触发。Trubolink 为我们组织管理了页面加载事件，并相应的触发了 `turboink:load` 事件。如果你要用 `DOMContentLoaded` 事件，使用后退按钮，导航离开（跳转）页面，页面不会正确的初始化 React，并且会报错。使用 `turboink:load` 事件会确保 React 每次都能初始化、页面被渲染。

❺ 这行代码是普通的 JavaScript 代码，它使用 ID `pay-type-component` 来定位元素。后续我们将在 rails view 中创建这个元素。

❻ 本行代码是文件中最奇怪的代码。它甚至看起来不像 Javascript 代码！`ReactDOM.render()` 的作用是：使用 React 组件 `PayTypeSelector` 替换元素。在 JSX 文件中，实现这一点的方法是通过这个奇怪的类似 HTML 的值--`<PayTypeSelector/>`。当我们构建 `PayTypeSelector` 时，我们将看到一个更复杂的 JSX 示例；Webpack 编译 JSX 文件时，所做的部分工作是将这个奇怪的语法解释和生成能在浏览器中运行的 JavaScript 代码。我们能使用 `PayTypeSelector` 是因为我们在使用之前 `import` 了。

尽管只有六行代码，但它们包含了很多信息。它看起来有点奇怪，但也合理，当你多使用 React 之后，你会习惯的。接下来我们将定义 `PayTypeSelector`。

####  创建 **PayTypeSelector** 组件

我们已经说过了 `import` 的作用， 现在我们要了解它的工作原理。当 Webpack 把文件编译成浏览器执行的 bundle 时，它配置了绝对路径，用来定位我们引入的文件。第一路径是 node_modules。它是我们通过 Yarn 下载安装的第三方 JavaScript 库的位置，包括 React。

如果你查看 node_modules，它里面有非常多的目录，react 和 react-dom 也在其中。我们的代码不在 node_modules 目录下，而在 *app/javascript* 目录下。Webpacker 配置了 Webpack 查找这些被引入的文件。

Webpack 不仅仅是查找文件（像查找 *app/javascript/PayTypeSelector.jsx*）。Rails 和 Webpack 二者都想让我们把代码组织（写在）在不同的文件中，当我们需要导入 `PayTypeSelector` （`import`）时，Webpack就会把 *app/javascript/PayTypeSelector.jsx* 加载进来。

这可能有些奇怪，但是和引用第三方 JavaScript 库是一致的，并且它也允许我们这样在需要引入 `PayTypeSelector` 的文件中这样引入。当我们构建支付详情组件，我们也会这这样引入组件。

到现在为止，我们创建了文件 *app/javascript/PayTypeSelector/index.jsx*。文件包含了一个组件--渲染我们在 Rails view 中的下拉组件的额外 HTML 元素。


React 组件不需要做太多的工作。它必须是一个继承 `React.Component` 的类（`class`）， 类中必须要有一个 `render()` 方法，方法返回组件视图标签。

当然，运行在浏览器的常规 JavaScript 代码是没有类或方法。但是最新版本的 JavaScript 规范是支持创建类和方法的，和我们在 ruby 中的处理是一样的，Webpack 能将代码转换成能在浏览器中运行的代码。
语法将在你创建的 *app/javascript/PayTypeSelector/index.jsx* 文件进行演示：

```jsx
// app/javascript/PayTypeSelector/index.jsx
import React from 'react'

class PayTypeSelector extends React.Component {
  render() {
    return ( <div className="field">
        <label htmlFor="order_pay_type">Pay type</label>
        <select id="order_pay_type" name="order[pay_type]">
          <option value="">Select a payment method</option>
          <option value="Check">Check</option>
          <option value="Credit card">Credit card</option>
          <option value="Purchase order">Purchase order</option>
      </select>
      </div>
    );
  }
}
export default PayTypeSelector
```

在 `render()` 方法中，我们看见了很多 JSX 支持的类标签语法的使用。它看起来像 HTML，其实不是。通常认为它是 JSX，它和 HTML 之间存在一些细微的差别。

首先，它必须是格式化后的 XML，意思是每一个标签必须有一个闭合标签（例如：`<strong>foo</strong>`）或者是自闭和的标签（例如：`<input />`）。HTML 不要求这些，尤其是 `input` 元素。

其次，JSX 不能用 JavaScript 的属性关键字。你注意到，我们使用的 `className` 和 `htmlFor`。在普通的 HTML 中，我们使用 `class` 和 `for`，但这些都是 JavaScript 的保留字。标签和 HTML 不同之处详见 React 文档。

注意，和 Rails 表单 helper 一样，我们慎重地为 select 选择了 name 的值。它允许我们的 controller 找到相应的值，尽管他们来自 React 渲染的组件，而不是 Rails 渲染的值。

文件的最后一行包含了一些新内容：`export`。它和 `import` 相对应。在 Ruby 中，通过调用 `require()` 引入文件；任何类创建之后，都被插入到了全局的命名空间中。在 JavaScript 中你必须明确声明你要从文件中导出的内容。

尽管你能从一个文件中导出多个不同的类或者函数，在我们的例子中，我们只需要导出一个--PayTypeSelector。导出的语法是 `export default class`。

现在我们已经实现了我们的组件，并且在 pack 中创建了衔接代码来挂载组件，我们需要更新 Rails view 来使用它。

#### 在 Rails view 中使用 `PayTypeSelector` 组件

在 *app/views/orders/new.html.erb* 文件中，我们添加了 `javascript_pack_tag("hello_react")` 来验证我们的开发环境 Webpacker 是否正确安装和配置了 React，以及能否正常工作。让我们替换它，将刚刚创建的 *pay_type* 引入进来。

```html
<!-- app/views/orders/new.html.erb -->
<section class="depot_form">
  <h1>Please Enter Your Details</h1>
  <%= render 'form', order: @order %>
</section>
<%= javascript_pack_tag("pay_type") %>
```

最后需要做的事是，移除 Rails 渲染的支付类型 dropdown；增加 ID 为 `pay-type-component` 标签片段，以便 pack 文件的代码通知 React 在此处渲染。

```html
<!-- app/views/orders/_form.html.erb -->
  <div class="field">
    <%= form.label :email %>
    <%= form.email_field :email, size: 40 %>
  </div>
  <div id='pay-type-component'></div>
  <div class="actions">
    <%= form.submit 'Place Order' %>
  </div>
<% end %>
```

元素的类型不重要，因为 React 会替换它，但 div 标签在语义上是合适的。

随着我们新支付组件替换完成，刷新结账页面，你应该看见新的支付类型 dropdown。你应该可以选择一个支付类型，支付之后，在数据库中能看见正确的数据。

我们现在准备好了，构建我们对客户讲的动态表单。React 组件根据组件内部状态来渲染视图，这意味着，我们需要捕获选中的类型作为组件状态，并基于它渲染不同的表单字段。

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

要注意我们没有直接引用 `onChange` 的值而是使用一对花括号包裹起来。这是 JSX 的另一个特性也是实现动态渲染的必要部分。花括号允许我们插入 JavaScript 代码，更像是 Ruby 中的 `#{...}` 或者像 ERB 中的 `<%= ... %>`。React 清楚重渲染 HTML 的时候在正确的地方引用值。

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

那么在这个新函数中我们做了什么？回想一下，一个 React 组件无非就是一个 view 和一堆状态；当状态变化了，view 就会调用组件的 `render()` 函数进行重新渲染。我们想要 view 在用户改变了支付类型时重新渲染，那么我们就需要获取当前选择的支付类型作为组件状态。

我们可以通过基类 `React.Component` 提供的 `setState()` 函数来实现：

```jsx
// app/javascript/PayTypeSelector/index.jsx
onPayTypeSelected(event) {
  this.setState({ selectedPayType: event.target.value });
}
```

令人惊讶的是这样还不能工作，因为 `this` 是 `undefined`。理解 JavaScript 中的 `this` 和 Ruby 中的 `self` 类似，因为它通常是作为当前实例对类的引用，就像 Ruby 中那样。但是“通常”并不意味着“总是”。

究其原因，是 JavaScript 的类和函数都是函数。当你在 JavaScript 中调用一个函数，很可能这个函数内部的 `this` 值发生了变化。当你调用一个类的实例对象中的方法时，这个方法就是一个函数，而它的 `this` 值是当前实例对象...但当方法的调用者变成一个事件监听时情况又会变得不同。

要想深入理解 `this` 的机制已经超出了本书的范围，但是简单解释一下就是，我们在事件树上传递了一个函数，事件触发时的 `this` 对象就包含这个函数——我们非常愿意只是这么使用 `this`——而这个函数并不会被 JavaScript 保存（JavaScript 中的 `this` 是一个非常复杂的概念）。

为了确保 `this` 被保存为确定的上下文环境，我们可以通过 `bind()` 在调用函数的时候手动传入一个 `this`，而这个 `this` 被设置为当前环境类的一个实例。`bind()` 会返回一个新函数，该函数的 `this` 永远是我们期望的那个。

`this.onPayTypeSelected = this.onPayTypeSelected.bind(this)`

唯一的诀窍是确保执行代码触发事件前的时刻，`this` 的值是正确的。JavaScript 的类都有一个构造函数，就像 Ruby 的类一样，而构造函数是执行代码的正确地方。我们还没有声明一个构造函数；而事实证明，React 组件的构造函数接受一个参数 `props` 同时要把它传递给父类。我们也应该初始化状态。这意味着我们的构造函数可能如下所示：

```jsx
// app/javascript/PayTypeSelector/index.jsx
class PayTypeSelector extends React.Component {
  constructor(props) {
    super(props);
    this.onPayTypeSelected = this.onPayTypeSelected.bind(this);
    this.state = { selectedPayType: null };
  }
```

在 `render()` 中，我们可以通过访问 `this.state.selectedPayType` 检验状态值，该值会是选择框带来的一个字符串值。

我们现在想要基于 `this.state.selectedPayType` 的值渲染一个自定义组件。我们不能只是简单的在 JSX 里写控制逻辑，但是我们可以通过声明变量的方式插入动态组件，注意组件变量要首字母也大写。这是 JSX 中另一个有用的功能。我们的代码就如下所示：

```jsx
let PayTypeCustomComponent = «to be determined»
return (
  <div>
    <div className="field">
      <label htmlFor="order_pay_type">Pay type</label>
      <select id="pay_type" onChange={this.onPayTypeSelected} name="order[pay_type]">
        <option value="">Select a payment method</option>
        <option value="Check">Check</option>
        <option value="Credit card">Credit card</option>
        <option value="Purchase order">Purchase order</option>
      </select>
    </div>
    <PayTypeCustomComponent />
  </div>
);
```

这意味着我们需要为每一种支付类型定义组件，包括一个没有选择支付类型时的空组件。我们会把这些组件 `import` 进入 `PayTypeSelector` 然后，基于状态值，将它们的值分配给局部变量 `PayTypeCustomComponent`。首先，让我们先引入这些一会会去创建的引入文件：

```jsx
// app/javascript/PayTypeSelector/index.jsx
import React from 'react'

import NoPayType from './NoPayType';
import CreditCardPayType from './CreditCardPayType';
import CheckPayType from './CheckPayType';
import PurchaseOrderPayType from './PurchaseOrderPayType';
```

需要注意的是，我们引入的每一个文件都用了 `./` 符号。它告诉了 Webpack 来定位相同目录下的文件。因为这些文件的路径写在 *app/javascript/PayTypeSelector/index.jsx*，于是 Webpack 会去寻找 *app/javascript/PayTypeSelector* 目录。希望你能掌握围绕 Rails 在 *index.jsx* 中使用文件夹的原则逻辑。这意味着 *app/javascript/PayTypeSelector* 中含有所需的所有组件的文件。

接下来，我们根据 `this.state.selectedPayType` 的值，来优化 `render()` 方法的处理逻辑，正确地渲染组件：

```jsx
// app/javascript/PayTypeSelector/index.jsx
render() {
  let PayTypeCustomComponent = NoPayType;
  if (this.state.selectedPayType == "Credit card") {
    PayTypeCustomComponent = CreditCardPayType;
  } else if (this.state.selectedPayType == "Check") {
    PayTypeCustomComponent = CheckPayType;
  } else if (this.state.selectedPayType == "Purchase order") {
    PayTypeCustomComponent = PurchaseOrderPayType;
  }
  return (
    <div>
      <div className="field">
        <label htmlFor="order_pay_type">Pay type</label>
        <select id="order_pay_type" onChange={this.onPayTypeSelected} name="order[pay_type]">
          <option value="">Select a payment method</option>
          <option value="Check">Check</option>
          <option value="Credit card">Credit card</option>
          <option value="Purchase order">Purchase order</option>
        </select>
      </div>
      <PayTypeCustomComponent />
    </div>
  );
}
```

请注意元素标签的变化--增加了 `<PayTypeCustomComponent />`，我们已经将整个内容放进了一个 `div` 标签了。React 必须有单个的顶级元素（只有一个根节点），并且由于 CSS 的工作原理，表单的每一行必须在 class 为 field 的 div 标签内。现在来看看我们的组件。第一行是最简单的，`NoPayType`：

```jsx
// app/javascript/PayTypeSelector/NoPayType.jsx
import React from 'react'
class NoPayType extends React.Component {
  render() {
    return (<div></div>);
  }
}
export default NoPayType
```

尽管它什么都没做，它提供了清晰的格式来放置我们稍后想要的 UI（举个例子，提示用户选择一个支付类型），接下来是 `CheckPayType`：

```jsx
// app/javascript/PayTypeSelector/CheckPayType.jsx
import React from 'react'
class CheckPayType extends React.Component {
  render() {
    return (
      <div>
        <div className="field">
          <label htmlFor="order_routing_number">Routing #</label>
          <input type="password" name="order[routing_number]" id="order_routing_number" />
        </div>
        <div className="field">
          <label htmlFor="order_account_number">Account #</label>
          <input type="text" name="order[account_number]" id="order_account_number" />
        </div>
      </div>
    );
  }
}
export default CheckPayType
```

请注意，`input` 是自闭合，这在 HTML 中不是必须的，但在 JSX 中是必须的。`CreditCardPayType` 也是类似的：

```jsx
// app/javascript/PayTypeSelector/CreditCardPayType.jsx
import React from 'react'
class CreditCardPayType extends React.Component {
  render() {
    return (
      <div>
        <div className="field">
          <label htmlFor="order_credit_card_number">CC #</label>
          <input type="password" name="order[credit_card_number]" id="order_credit_card_number" />
        </div>
        <div className="field">
          <label htmlFor="order_expiration_date">Expiry</label>
          <input type="text" name="order[expiration_date]" id="order_expiration_date" size="9" placeholder="e.g. 03/19" />
        </div>
      </div>
    );
  }
}
export default CreditCardPayType
```

最后是 `PurchaseOrderPayType`：

```jsx
// app/javascript/PayTypeSelector/PurchaseOrderPayType.jsx
import React from 'react'
class PurchaseOrderPayType extends React.Component {
  render() {
    return (
      <div>
        <div className="field">
          <label htmlFor="order_po_number">PO #</label>
          <input type="password" name="order[po_number]" id="order_po_number" />
        </div>
      </div>
    );
  }
}
export default PurchaseOrderPayType
```

请注意，我们明智地选择了字段的 `name` 的值来匹配 Rails 的约定。当我们的 React 组件使用像 `order[credit_card_number]` 这样的名称，我们就可以用 `params[:order][:credit_card_number]` 来获取字段的值，稍后我们会看到。

假如你刷新页面，并且选择了不同支付类型，你将看到表单动态切换成该支付类型相对应的字段！看接下来的截图。

![](images/13/3.png)

![](images/13/4.png)

![](images/13/5.png)

为了方便在控制器中获取参数值，我们把这些新参数添加到 `order_params()` 中，让我们把它变得更清晰一点--创建一个名叫 `pay_type_params()` 的方法，返回和支付类型相对应的参数：

```ruby
# app/controllers/orders_controller.rb
def pay_type_params
  if order_params[:pay_type] == "Credit card"
    params.require(:order).permit(:credit_card_number, :expiration_date)
  elsif order_params[:pay_type] == "Check"
    params.require(:order).permit(:routing_number, :account_number)
  elsif order_params[:pay_type] == "Purchase order"
    params.require(:order).permit(:po_number)
  else
    {}
  end
end
```

我们可以使用这些参数提交支付详情到客户后台支付处理系统--我们会在迭代 *Iteration I2: Connecting to a Slow Payment Processor with Active Job* 进行处理。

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

## 迭代 H2：测试 JavaScript 函数

现在我们已经编写了一些应用级的 JavaScript 函数，所以我们需要相应的测试保证 JavaScript 函数按预期运作。

测试 JavaScript 函数需要多个步骤，首先要访问商铺首页，然后选择商品，并把商品添加至购物车中，最后进行付款，并填写付款相关信息和选择相应的支付类型。从测试角度出发，测试过程中需要同时使用 Rails 服务器和浏览器。

为了达到上述测试环境，Rails 需要启用一个常用版本的 Google Chrome 浏览器，也叫做 ChromeDriver。ChromeDriver 中包含一些可编程的接口，使自动化成为可能，同时也使 Capybara 的结合成为可能，其中 Capybara 是一个驱动自动化的工具。

这种对于软件集成版本进行的测试称为 *系统测试（system test）*。根据该名字，我们能够清楚知道该测试需要利用浏览器、web 服务器、应用本身以及数据库进行端到端的场景测试。

在前面章节创建脚手架时，Rails 就已经自动创建了进行基础检测的系统测试。现在我们需要运行这些测试并保证它们都运行通过。如果你此时正在使用的是一台虚拟机，在运行测试前还需要进行一个修改。编辑 *test/application_system_test_case.rb* 文件，将其中的 `:chrome` 修改为 `:headless_chrome`，使系统测试时浏览器无需显示在屏幕上，具体代码如下。

```ruby
# test/application_system_test_case.rb

require "test_helper"

class ApplicationSystemTestCase < ActionDispatch::SystemTestCase
  driven_by :selenium, using: :headless_chrome, screen_size: [1400, 1400]
end
```

接着使用 `bin/rails test:system` 命令运行已经编写好的系统测试，运行结果输出如下。

```
$ bin/rails test:system
Run options: --seed 24492
# Running:
Capybara starting Puma...
* Version 4.3.0 , codename: Mysterious Traveller
* Min threads: 0, max threads: 4
* Listening on tcp://127.0.0.1:55293
....[Screenshot]: depot_q/tmp/screenshots/failures_test_updating_a_Product.png
F
Failure:
ProductsTest#test_updating_a_Product [depot_q/test/system/products_test.rb:37]:
expected to find text "Product was successfully updated"
in
"HOME\nQUESTIONS\nNEWS\nCONTACT\nEditing Product\n1 error prohibited this pro...
rails test test/system/products_test.rb:27
.
Finished in 11.702929s, 0.5127 runs/s, 0.5127 assertions/s.
6 runs, 6 assertions, 1 failures, 0 errors, 0 skips
```

看起来有失败的测试。主要是由于 Rails 生成的系统测试在我们添加 model 的验证后没有修改，导致系统测试中将书籍名称修改为已经存在的书籍名称出现错误。而 `bin/rails test` 并不会运行系统测试，所以之前我们无从得知系统测试出现的问题。接下来我们只要将书籍名称修改为未被使用过的即可，具体修改如下。

```ruby
# test/system/products_test.rb

test "updating a Product" do
  visit products_url
  click_on "Edit", match: :first

  fill_in "Description", with: @product.description
  fill_in "Image url", with: @product.image_url
  fill_in "Price", with: @product.price
  fill_in "Title", with: "Karel The Robot in a Nutshell"
  click_on "Update Product"

  assert_text "Product was successfully updated"
  click_on "Back"
end
```

现在如果再运行系统测试所有测试都应该通过。

```
> bin/rails test:system
Run options: --seed 22342
# Running:
Capybara starting Puma...
* Version 4.3.0 , codename: Mysterious Traveller
* Min threads: 0, max threads: 4
* Listening on tcp://127.0.0.1:53853
Capybara starting Puma...
* Version 4.3.0 , codename: Mysterious Traveller
* Min threads: 0, max threads: 4
* Listening on tcp://127.0.0.1:53863
.......
Finished in 9.359573s, 0.7479 runs/s, 0.8547 assertions/s.
7 runs, 8 assertions, 0 failures, 0 errors, 0 skips
```

这个调试过程有效地向我们展示了系统测试的详情。它们都是从用户通过浏览器操作系统的视角出发编写，同时测试断言也是从浏览器的角度出发。这种测试方式使我们能够更加真实地模拟用户操作。

下面让我们接着编写系统测试，以此验证 JavaScript 函数的正确性。首先在测试中要描述操作行为，然后再检查操作后产生的影响，这些我们都要在 *test/system/orders_test.rb* 中编写，其中的部分测试代码在创建脚手架时已经自动生成。

```ruby
# test/system/orders_test.rb

require "application_system_test_case"

class OrdersTest < ApplicationSystemTestCase
  setup do
    @order = orders(:one)
  end

  test "visiting the index" do
    visit orders_url
    assert_selector "h1", text: "Orders"
  end

  test "destroying a Order" do
    visit orders_url
    page.accept_confirm do
      click_on "Destroy", match: :first
    end

    assert_text "Order was successfully destroyed"
  end

  test "check routing number" do
    visit store_index_url
    
    click_on 'Add to Cart', match: :first
    
    click_on 'Checkout'
    
    fill_in 'order_name', with: 'Dave Thomas'
    fill_in 'order_address', with: '123 Main Street'
    fill_in 'order_email', with: 'dave@example.com'
    
    assert_no_selector "#order_routing_number"
    
    select 'Check', from: 'Pay type'
    
    assert_selector "#order_routing_number"
  end
end
```

正如我们所看到的，测试中使用几句代码描述了整个操作步骤。首先通过 `visit()` 访问页面，然后定位到文本为 "Add to Cart" 的 `:first` 按钮，并通过 `click_on()` 按下它。接着再通过 `click_on()` 按钮按下 "Checkout" 按钮。接着通过 `fill_in()` 填写名称、地址和邮件地址信息。

在这个测试中，我们验证了一个猜想，那就是路由数量字段还不在页面上。我们通过 `assert_no_selector()` 来验证，并且传递了一个 `"#order_routing_number"` 参数，它是一个 CSS 选择器意思是“任何 `id` 是 `"order_routing_number"` 的元素”。做完这些，我们 `select()` 了值为 `"Check"` 的 `"Pay type"` 选择框。然后断言了路由数量字段的表单展示在页面上，我们使用 `assert_selector()` 来断言。

Capybara 使用轻量代码的、紧凑的、可阅读的 API 来实现上述功能。对于一些附加信息和更多的方法，我们推荐你去了解一下 Capybara 提供的领域特定语言（DSL）。

现在让我们运行刚刚写完的测试：

```bash
$ bin/rails test:system
Run options: --seed 26203

# Running:

Capybara starting Puma...
* Version 3.12.1 , codename: Llamas in Pajamas
* Min threads: 0, max threads: 4
* Listening on tcp://127.0.0.1:43449
Capybara starting Puma...
* Version 3.12.1 , codename: Llamas in Pajamas
* Min threads: 0, max threads: 4
* Listening on tcp://127.0.0.1:43749
.......

Finished in 13.963120s, 0.5013 runs/s, 0.5729 assertions/s.
7 runs, 8 assertions, 0 failures, 0 errors, 0 skips
```

当我们运行时，你可能注意到了这些数字。首先启动一个 web 服务，然后启动浏览器来运行你写的测试行为。一旦测试运行完成，web 服务和浏览器都会停止运行，然后把测试结果报告给你。这一切都取决于你下了什么行为指令和写了什么测试，然后表达为一个清晰简洁的系统测试。

要注意的是系统测试会比 model 或 controller 花费更多的时间，这就是为什么我们通常不直接运行 `bin/rails test`。

### 我们刚刚做了什么

- 我们将静态的 `form_select` 替换为动态的表单组件，它能够根据用户的选择变化。
- 通过 Webpacker 提供和集成所有必须的 JavaScript 依赖，使浏览器能够及时实现动态变化。
- 我们使用 Capybara 和 ChromeDriver 进行系统集成测试。

### 自习天地

下列是一些你可以自己尝试的任务：

- check 并不是唯一的支付类型，对应的 routing number 也不是唯一需要新增或删除的动态字段。所以需要扩展系统测试，使其包含其他支付类型和对应的新增字段。
- 添加测试检测 Add to Cart 和 Empty Cart 按钮是否正确显示和隐藏购物车。
- 为 [Iteration F3: Highlighting Changes](https://github.com/Lhasa23/AWDR6/wiki/11-Task-F-Add-a-Dash-of-Ajax#%E8%BF%AD%E4%BB%A3-f3%E5%8F%98%E5%8C%96%E9%AB%98%E4%BA%AE) 的高亮功能添加测试。
