## 迭代 F1： 移动购物车

我们的购物车通过 `CartController` 中的 `show` action 渲染到了相应的 *html.erb* 模板中。现在我们希望把购物车渲染到侧边栏中。这意味着它没有自己的页面，它将作为布局的一部分展示给所有页面。你可以使用 *局部模板* 达到这样的效果。

### 局部模板

编程语言提供了定义函数的功能。

### 修改交互

现在购物车已经被我们称至侧边栏，但 Add to Cart 按钮点击后交互也需要变化。按当前的情况分析，当添加商品至购物车时，与跳转到独立页面显示购物车内容相比，刷新当前页面肯定是更好的选择。

这次修改十分简单，只需要在 `create` action 结束时重定向至应用首页即可。

![index-page](images/11/11-1.png)

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_index_url }
      format.json { render :show,
        status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors,
        status: :unprocessable_entity }
    end
  end
end
```

此时如果我们观察单元测试的结果会发现其中有几个失败的测试用例：

```shell
bin/rails test

Run options: --seed 57801
# Running:
...E
Error:
ProductsControllerTest#test_should_show_product:
ActionView::Template::Error: 'nil' is not an ActiveModel-compatible
object. It must implement :to_partial_path.
app/views/layouts/application.html.erb:21:in
`_app_views_layouts_application_html_erb`
```

如果此时你通过 [http://localhost:3000/products](http://localhost:3000/products) 地址访问商品首页，将会显示如下错误页面：

![error-page](images/11/11-2.png)

该页面展示大量有价值的信息，信息将出现错误的源头指向了 `app/views/layouts/application.html.erb` 文件的第 23 行代码，并展示了出现的错误类型。接着我们可以在页面下方的控制台输出 `@cart.line_items` 的结果，控制台会显示 `'nil' is not an ActiveModel-compatible object` 的错误信息。

所以在商品展示的首页 `@cart` 是 `nil`，毕竟我们只在 store controller 中设置了购物车信息。既然已经弄清出现问题的原因，那么就将其修复，避免在不存在购物车的界面展示购物车展示错误：

```erb
<!-- app/views/layouts/application.html.erb -->
<nav class="side_nav">
  <% if @cart %>
  <div id="cart" class="carts">
    <%= render @cart %>
  </div>
  <% end %>

  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/questions">Questions</a></li>
    <li><a href="/news">News</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

