Welcome to the guifan wiki!


## 2.H5项目目录

       H5目录结构，项目资源存放有以下几个注意事项

1. assets 存放公用图片(记得压缩)、文件、样式资源
2. commo 存放封装的通用方法、样式
3. language 存放国际化文件，包含但不限于en.json、zh.json
4. router 路由存放以模块划分 示例如图所示
5. views 存放页面关模块(记得目录大驼峰命名、页面小驼峰命名)
6. config webpack相关配置文件

## 3. 及注释规范

##### 1.HTML标签

		标签必须合法且闭合、嵌套正确，标签名需小写
		标签语法无错误，需要符合语义化
		标签的自定义属性以data-开头，如：<a href="#" data-num='18'></a>
		除非有特定的功能、组件要求等，禁止随意使用id来定义元素样式

推荐：

```html
<div class="demo"></div>
```

不推荐：

```html
<div class="DEMO"></div>
	
<DIV CLASS="DEMO"></DIV>
```

##### 2.HTML文本、CDATA、JavaScript、meta标签某些属性等内容可大小写混合

```html
<!-- 优先使用 IE 最新版本和 Chrome Frame -->
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>

<!-- HTML文本内容 -->
<h1>I AM WHAT I AM </h1>

<!-- JavaScript 内容 -->
<script type="text/javascript">
	var demoName = 'demoName';
	...
</script>
	
<!-- CDATA 内容 -->
<script type="text/javascript"><![CDATA[
...
]]></script>
```

##### 3.元素属性

- 元素属性值使用双引号语法

- 元素属性值可以写上的都写上

  推荐：

  ```html
  <input type="text">
  	
  <input type="radio" name="name" checked="checked" >
  ```

  不推荐

  ```html
  <input type=text>	
  <input type='text'>
  	
  <input type="radio" name="name" checked >
  ```

##### 4.代码缩进

统一使用四个空格进行代码缩进，使得各编辑器表现一致（各编辑器有相关配置）

```html
<div class="E+app">
    <a href="#"></a>
</div>
```

##### 5.代码嵌套

元素嵌套规范，每个块状元素独立一行，内联元素可选

推荐

```html
<div>
    <h1></h1>
    <p></p>
</div>	
<p><span></span><span></span></p>
```

不推荐

```html
<div>
    <h1></h1><p></p>
</div>	
<p> 
    <span></span>
    <span></span>
</p>
```

段落元素与标题元素只能嵌套内联元素

推荐

```html
<h1><span></span></h1>
<p><span></span><span></span></p>
```

不推荐

```html
<h1><div></div></h1>
<p><div></div><div></div></p>
```

##### 6.单行注释

一般用于简单的描述，如某些状态描述、属性描述等

注释内容前后各一个空格字符，注释位于要注释代码的上面，单独占一行

推荐

```html
<!-- Comment Text -->
<div>...</div>
```

不推荐

```html
<div>...</div><!-- Comment Text -->	
	
<div><!-- Comment Text -->
    ...
</div>
```

##### 7.模块注释

一般用于描述模块的名称以及模块开始与结束的位置

注释内容前后各一个空格字符，`<!-- S Comment Text -->` 表示模块开始，`<!-- E Comment Text -->` 表示模块结束，模块与模块之间相隔一行

推荐

```html
<!-- S Comment Text A -->	
<div class="mod_a">
    ...
</div>
<!-- E Comment Text A -->
	
<!-- S Comment Text B -->	
<div class="mod_b">
    ...
</div>
<!-- E Comment Text B -->
```

不推荐

```html
<!-- S Comment Text A -->
<div class="mod_a">
    ...
</div>
<!-- E Comment Text A -->
<!-- S Comment Text B -->	
<div class="mod_b">
    ...
</div>
<!-- E Comment Text B -->
```

##### 8.嵌套模块注释

当模块注释内再出现模块注释的时候，为了突出主要模块，嵌套模块不再使用

```html
<!-- S Comment Text -->
<!-- E Comment Text -->
```

而改用

```html
<!-- /Comment Text -->
```

注释写在模块结尾标签底部，单独一行。

```html
<!-- S Comment Text A -->
<div class="mod_a">
		
    <div class="mod_b">
        ...
    </div>
    <!-- /mod_b -->
    	
    <div class="mod_c">
    	...
    </div>
    <!-- /mod_c -->
		
</div>
<!-- E Comment Text A -->
```



## 4. CSS规范

##### 1.代码格式化

样式书写一般有两种：一种是紧凑格式 (Compact)

```css
.jdc{ display: block;width: 50px;}
```

一种是展开格式（Expanded）

```css
.jdc{
    display: block;
    width: 50px;
}
```

##### 2.代码大小写

样式选择器，属性名，属性值关键字全部使用小写字母书写，属性字符串允许使用大小写。

```css
/* 推荐 */
.jdc{
	display:block;
}
	
/* 不推荐 */
.JDC{
	DISPLAY:BLOCK;
}
```

##### 3.选择器

- 尽量少用通用选择器 `*`
- 不使用 ID 选择器
- 不使用无具体语义定义的标签选择器

```css
/* 推荐 */
.jdc {}
.jdc li {}
.jdc li p{}

/* 不推荐 */
*{}
#jdc {}
.jdc div{}
```

##### 4.代码缩进

统一使用四个空格进行代码缩进，使得各编辑器表现一致（各编辑器有相关配置）

```css
.jdc {
    width: 100%;
    height: 100%;
}
```

##### 5.分号

每个属性声明末尾都要加分号

```css
.jdc {
    width: 100%;
    height: 100%;
}
```

6.代码易读性

左括号与类名之间一个空格，冒号与属性值之间一个空格

```css
/* 推荐 */
.jdc { 
    width: 100%; 
}
/* 不推荐 */
.jdc{ 
    width:100%;
}
```

逗号分隔的取值，逗号之后一个空格

```css
/* 推荐 */
.jdc {    box-shadow: 1px 1px 1px #333, 2px 2px 2px #ccc;}
/* 不推荐 */
.jdc {
    box-shadow: 1px 1px 1px #333,2px 2px 2px #ccc;
}
```

为单个css选择器或新申明开启新行

```css
/* 推荐 */
.jdc, 
.jdc_logo, 
.jdc_hd {
    color: #ff0;
}
.nav{
    color: #fff;
}
/* 不推荐 */
.jdc,jdc_logo,.jdc_hd {
    color: #ff0;
}.nav{
    color: #fff;
}
```

颜色值 `rgb()` `rgba()` `hsl()` `hsla()` `rect()` 中不需有空格，且取值不要带有不必要的 0

属性值十六进制数值能用简写的尽量用简写

```css
/* 推荐 */
.jdc {
    color: #fff;
}
/* 不推荐 */
.jdc {
    color: #ffffff;
}
```

不要为 `0` 指明单位

```css
/* 推荐 */
.jdc {
    margin: 0 10px;
}
/* 不推荐 */
.jdc {
    margin: 0px 10px;
}
```

##### 7.属性值引号

css属性值需要用到引号时，统一使用单引号

```css
/* 推荐 */
.jdc { 
	font-family: 'Hiragino Sans GB';
}

/* 不推荐 */
.jdc { 
	font-family: "Hiragino Sans GB";
}
```

##### 8.属性书写顺序

建议遵循以下顺序：

1. 布局定位属性：display / position / float / clear / visibility / overflow
2. 自身属性：width / height / margin / padding / border / background
3. 文本属性：color / font / text-decoration / text-align / vertical-align / white- space / break-word
4. 其他属性（CSS3）：content / cursor / border-radius / box-shadow / text-shadow / background:linear-gradient …

```css
.jdc {
    display: block;
    position: relative;
    float: left;
    width: 100px;
    height: 100px;
    margin: 0 10px;
    padding: 20px 0;
    font-family: Arial, 'Helvetica Neue', Helvetica, sans-serif;
    color: #333;
    background: rgba(0,0,0,.5);
    -webkit-border-radius: 10px;
    -moz-border-radius: 10px;
    -o-border-radius: 10px;
    -ms-border-radius: 10px;
    border-radius: 10px;
}
```

##### 9.CSS3浏览器私有前缀写法

CSS3 浏览器私有前缀在前，标准前缀在后

```css
.jdc { 
    -webkit-border-radius: 10px;
    -moz-border-radius: 10px;
    -o-border-radius: 10px;
    -ms-border-radius: 10px;
    border-radius: 10px;
}
```



## 5.命名规范

##### 1.文件命名规范

由历史原因及个人习惯引起的 DOM 结构、命名不统一，导致不同成员在维护同一页面时，效率低下，迭代、维护成本极高

- 项目文件夹：projectname
- 样式文件夹：css
- 脚本文件夹：js
- 样式类图片文件夹：img

##### 2.图片命名规范

语义化+模块化(可选)

##### 3.ClassName命名

ClassName的命名应该尽量精短、明确，必须以**字母开头命名**，且**全部字母为小写**，单词之间**统一使用下划线** “_” 连接

1. 命名原则 ---- 基于姓氏命名法（继承 + 外来）

   祖先模块不能出现下划线，除了是全站公用模块，如 `mod_` 系列的命名：

    推荐

   ```html
   <div class="modulename">
       <div class="modulename_info">
           <div class="modulename_son"></div>
           <div class="modulename_son"></div>
           ...	
       </div>
   </div>
   <!-- 这个是全站公用模块，祖先模块允许直接出现下划线 -->
   <div class="mod_info">
       <div class="mod_info_son"></div>
       <div class="mod_info_son"></div>
       ...
   </div>
   ```

   不推荐

   ```html
   <div class="modulename_info">
   		<div class="modulename_info_son"></div>
   		<div class="modulename_info_son"></div>
   		...		
   </div>
   ```

   在子孙模块数量可预测的情况下，严格继承祖先模块的命名前缀

   ```html
   <div class="modulename">
   		<div class="modulename_cover"></div>
   		<div class="modulename_info"></div>
   </div>
   ```

   当子孙模块超过4级或以上的时候，可以考虑在祖先模块内具有识辨性的独立缩写作为新的子孙模块

   推荐

   ```html
   <div class="modulename">
   	<div class="modulename_cover"></div>
   	<div class="modulename_info">
       	<div class="modulename_info_user">
       		<div class="modulename_info_user_img">
       			<img src="" alt="">
       			<!-- 这个时候 miui 为 modulename_info_user_img 首字母缩写-->
       			<div class="miui_tit"></div>
       			<div class="miui_txt"></div>
       			...
       		</div>
       	</div>
       	<div class="modulename_info_list"></div>
   	</div>
   </div>
   ```

   不推荐

   ```html
   <div class="modulename">
   	<div class="modulename_cover"></div>
   	<div class="modulename_info">
       	<div class="modulename_info_user">
       		<div class="modulename_info_user_img">
       			<img src="" alt="">
       			<div class="modulename_info_user_img_tit"></div>
       			<div class="modulename_info_user_img_txt"></div>
       			...
       		</div>
       	</div>
       	<div class="modulename_info_list"></div>
   	</div>
   </div>
   ```

##### 4.模块命名

全站公共模块：以 `mod_` 开头

```html
<div class="mod_yours"></div>
```

业务公共模块：以 `业务名_mod_` 开头

```html
<div class="paipai_mod_yours"></div>
```

##### 5.常用命名推荐

**注意**：ad、banner、gg、guanggao 等有机会和广告挂勾的字眠不建议直接用来做ClassName，因为有些浏览器插件（Chrome的广告拦截插件等）会直接过滤这些类名，因此

```html
<div class="ad"></div>
```

这种广告的英文或拼音类名不应该出现

另外，**敏感不和谐字眼**也不应该出现，如：

```html
<div class="fuck"></div>
<div class="jer"></div>
<div class="sm"></div>
<div class="gcd"></div> 
<div class="ass"></div> 
<div class="KMT"></div> 
...
```

常见名

| ClassName              | 含义                                     |
| :--------------------- | :--------------------------------------- |
| about                  | 关于                                     |
| account                | 账户                                     |
| arrow                  | 箭头图标                                 |
| article                | 文章                                     |
| aside                  | 边栏                                     |
| audio                  | 音频                                     |
| avatar                 | 头像                                     |
| bg,background          | 背景                                     |
| bar                    | 栏（工具类）                             |
| branding               | 品牌化                                   |
| crumb,breadcrumbs      | 面包屑                                   |
| btn,button             | 按钮                                     |
| caption                | 标题，说明                               |
| category               | 分类                                     |
| chart                  | 图表                                     |
| clearfix               | 清除浮动                                 |
| close                  | 关闭                                     |
| col,column             | 列                                       |
| comment                | 评论                                     |
| community              | 社区                                     |
| container              | 容器                                     |
| content                | 内容                                     |
| copyright              | 版权                                     |
| current                | 当前态，选中态                           |
| default                | 默认                                     |
| description            | 描述                                     |
| details                | 细节                                     |
| disabled               | 不可用                                   |
| entry                  | 文章，博文                               |
| error                  | 错误                                     |
| even                   | 偶数，常用于多行列表或表格中             |
| fail                   | 失败（提示）                             |
| feature                | 专题                                     |
| fewer                  | 收起                                     |
| field                  | 用于表单的输入区域                       |
| figure                 | 图                                       |
| filter                 | 筛选                                     |
| first                  | 第一个，常用于列表中                     |
| footer                 | 页脚                                     |
| forum                  | 论坛                                     |
| gallery                | 画廊                                     |
| group                  | 模块，清除浮动                           |
| header                 | 页头                                     |
| help                   | 帮助                                     |
| hide                   | 隐藏                                     |
| hightlight             | 高亮                                     |
| home                   | 主页                                     |
| icon                   | 图标                                     |
| info,information       | 信息                                     |
| last                   | 最后一个，常用于列表中                   |
| links                  | 链接                                     |
| login                  | 登录                                     |
| logout                 | 退出                                     |
| logo                   | 标志                                     |
| main                   | 主体                                     |
| menu                   | 菜单                                     |
| meta                   | 作者、更新时间等信息栏，一般位于标题之下 |
| module                 | 模块                                     |
| more                   | 更多（展开）                             |
| msg,message            | 消息                                     |
| nav,navigation         | 导航                                     |
| next                   | 下一页                                   |
| nub                    | 小块                                     |
| odd                    | 奇数，常用于多行列表或表格中             |
| off                    | 鼠标离开                                 |
| on                     | 鼠标移过                                 |
| output                 | 输出                                     |
| pagination             | 分页                                     |
| pop,popup              | 弹窗                                     |
| preview                | 预览                                     |
| previous               | 上一页                                   |
| primary                | 主要                                     |
| progress               | 进度条                                   |
| promotion              | 促销                                     |
| rcommd,recommendations | 推荐                                     |
| reg,register           | 注册                                     |
| save                   | 保存                                     |
| search                 | 搜索                                     |
| secondary              | 次要                                     |
| section                | 区块                                     |
| selected               | 已选                                     |
| share                  | 分享                                     |
| show                   | 显示                                     |
| sidebar                | 边栏，侧栏                               |
| slide                  | 幻灯片，图片切换                         |
| sort                   | 排序                                     |
| sub                    | 次级的，子级的                           |
| submit                 | 提交                                     |
| subscribe              | 订阅                                     |
| subtitle               | 副标题                                   |
| success                | 成功（提示）                             |
| summary                | 摘要                                     |
| tab                    | 标签页                                   |
| table                  | 表格                                     |
| txt,text               | 文本                                     |
| thumbnail              | 缩略图                                   |
| time                   | 时间                                     |
| tips                   | 提示                                     |
| title                  | 标题                                     |
| video                  | 视频                                     |
| wrap                   | 容器，包，一般用于最外层                 |
| wrapper                | 容器，包，一般用于最外层                 |



## 6. JavaScript规范

编码规范

统一团队的编码规范，有助于代码的维护。本章是传统意义上的 `Style Guideline`，目的是统一一些相对主观化的代码风格。

##### 1.单行代码块

在单行代码块中使用空格

*不推荐*

```javascript
function foo () {return true}
if (foo) {bar = 0}
```

*推荐*

```javascript
function foo () { return true }
if (foo) { bar = 0 }
```

##### 2.大括号风格

在编程过程中，大括号风格与缩进风格紧密联系，用来描述大括号相对代码块位置的方法有很多。在 JavaScript 中，主要有三种风格，如下：

- **One True Brace Style**

  ```javascript
  if (foo) {
    bar()
  } else {
    baz()
  }
  ```

- **Stroustrup**

  ```javascript
  if (foo) {
    bar()
  }
  else {
    baz()
  }
  ```

- **Allman**

  ```javascript
  if (foo)
  {
    bar()
  }
  else
  {
    baz()
  }
  ```

我们团队约定使用 `One True Brace Style` 风格

##### 3.变量命名

当命名变量时，主流分为驼峰式命名（constiableName）和下划线命名（constiable_name）两大阵营。

```
团队约定使用驼峰式命名
```

##### 4.拖尾逗号

在 ECMAScript5 里面，对象字面量中的拖尾逗号是合法的，但在 IE8（非 IE8 文档模式）下，当出现拖尾逗号，则会抛出错误。

拖尾逗号的例子：

```javascript
const foo = {  
    name: 'foo',
    age: '22',
}
```

拖尾逗号的好处是，简化了对象和数组添加或删除元素，我们只需要修改新增的行即可，并不会增加差异化的代码行数。

##### 5.逗号空格

逗号前后的空格可以提高代码的可读性，团队约定在逗号后面使用空格，逗号前面不加空格。

不推荐

```javascript
const foo = 1,bar = 2
const foo = 1 , bar = 2
const foo = 1 ,bar = 2
```

推荐

```javascript
const foo = 1, bar = 2
```

##### 6.逗号风格

逗号分隔列表时，在 JavaScript 中主要有两种逗号风格：

- 标准风格，逗号放置在当前行的末尾
- 逗号前置风格，逗号放置在下一行的开始位置

*推荐*

```javascript
const foo = 1,
    bar = 2

const foo = ['name',
            'age']
```

*不推荐*

```javascript
const foo = 1
,
bar = 2

const foo = 1
, bar = 2

const foo = ['name'
          , 'age']
```

##### 7.计算属性的空格

团队约定在对象的计算属性内，禁止使用空格

*推荐*

```javascript
obj['foo']
```

*不推荐*

```javascript
obj['foo' ]
obj[ 'foo']
obj[ 'foo' ]
```

##### 8.函数调用

为了避免语法错误，团队约定在函数调用时，禁止使用空格

*推荐*

```javascript
fn()
```

*不推荐*

```javascript
fn ()
fn
()
```

##### 9.缩进

代码保持一致的缩进，是作为工程师的职业素养。但缩进用两个空格，还是四个空格，是用 `Tab` 还是空格呢？这样的争论太多了，也得不出答案。本规范结合了市面上优秀的开源项目，姑且约定使用 `空格` 来缩进，而且缩进使用两个空格。

那是不是不能使用 `Tab` 进行缩进了？我们可以通过配置 `.editorconfig` ，将 `Tab` 自动转换为空格。

##### 10.对象字面量的键值缩进

团队约定对象字面量的键和值之间不能存在空格，且要求对象字面量的冒号和值之间存在一个空格

*推荐*

```javascript
const obj = { 'foo': 'haha' }
```

*不推荐*

```javascript
const obj = { 'foo' : 'haha' }
```

##### 11.构造函数首字母大写

在 JavaScript 中 `new` 操作符用来创建某个特定类型的对象的一个实例，该类型的对象是由一个构造函数表示的。由于构造函数只是常规函数，唯一区别是使用 `new` 来调用。所以我们团队约定构造函数的首字母要大小，以此来区分构造函数和普通函数。

*推荐*

```javascript
const fooItem = new Foo()
```

*不推荐*

```javascript
const fooItem = new foo()
```

##### 12.构造函数的参数

在 JavaScript 中，通过 `new` 调用构造函数时，如果不带参数，可以省略后面的圆括号。但这样会造成与整体的代码风格不一致，所以团队约定使用圆括号

*推荐*

```javascript
const person = new Person()
```

*不推荐*

```javascript
const person = new Person
```

##### 13.链式调用

链式调用如果放在同一行，往往会造成代码的可读性差，但有些时候，短的链式调用并不会影响美观。所以本规范约定一行最多只能有四个链式调用，超过就要求换行。

##### 14.空行

空白行对于分离代码逻辑有帮助，但过多的空行会占据屏幕的空间，影响可读性。团队约定最大连续空行数为 2

*推荐*

```javascript
const a = 1


const b = 2
```

*不推荐*

```javascript
const a = 1



const b = 2
```

##### 15.链式赋值

链式赋值容易造成代码的可读性差，所以团队约定禁止使用链式赋值

*推荐*

```javascript
const a = 1
const b = 1
const c = 1
```

*不推荐*

```javascript
const a = b = c = 1
```

##### 16.变量声明

JavaScript 允许在一个声明中，声明多个变量。团队约定在声明变量时，一个声明只能有一个变量

*推荐*

```javascript
const a
const b
const c
```

*不推荐*

```javascript
const a, b, c
```

##### 17.分号

JavaScript 在所有类 C 语言中是比较独特的，它不需要在每个语句的末尾有分号。在很多情况下，JavaScript 引擎可以确定一个分号应该在什么位置然后自动添加它。此特征被称为 自动分号插入 (ASI)，被认为是 JavaScript 中较为有争议的特征。

团队中对于是否应该使用分号，也有许多争论，本规范推荐不使用分号，因为我们认为好的工程师应该知道什么时候该加，什么时候不该加。

相关参考 ：[semi](http://eslint.org/docs/rules/semi)

##### 18.代码块空格

一致性是任何风格指南的重要组成部分。虽然在哪里放置块的开括号纯属个人偏好，但在整个项目中应该保持一致。不一致的风格将会分散读者阅读代码的注意力。

```
团队约定代码块前要添加空格
```

*推荐*

```javascript
if (a) {
  b()
}

function a () {}
```

*不推荐*

```javascript
if (a){
  b()
}

function a (){}
```

##### 19.函数声明的空格

当格式化一个函数，函数名或 function 关键字与左括号之间允许有空白。命名函数要求函数名和 function 关键字之间有空格，但是匿名函数要求不加空格。

```
团队约定函数括号前要加空格
```

*推荐*

```javascript
function func (x) {
  // ...
}
```

*不推荐*

```javascript
function func(x) {
  // ...
}
```

##### 20.操作符的空格

团队约定操作符前后都需要添加空格

*推荐*

```javascript
const sum = 1 + 2
```

*不推荐*

```javascript
const sum = 1+2
```



## 7. vue开发规范

优先准守vue官方开发规范 [点击这里](https://cn.vuejs.org/v2/style-guide/index.html#)

##### 1.普通变量命名规范

- 命名方法 ：驼峰命名法

- 命名规范 ：

  1. 命名必须是跟需求的内容相关的词，比如说我想申明一个变量，用来表示我的学校，那么我们可以这样定义

     ```vue
     const mySchool = "我的学校";
     ```

  2. 命名是复数的时候需要加**s**,比如说我想申明一个数组，表示很多人的名字，那么我们可以这样定义

     ```vue
     const names = new Array();
     ```

##### 2.常量

- 命名方法 : 全部大写

- 命名规范 : 使用大写字母和下划线来组合命名，下划线用以分割单词。

  ```vue
  const MAX_COUNT = 10
  const URL = 'https://www.baidu.com/'
  ```

##### 3.组件命名规范

- PascalCase (单词首字母大写命名)是最通用的**声明**约定

  ```vue
  AbcdDatePicker,AbcdTable
  ```

- kebab-case (短横线分隔命名) 是最通用的**使用**约定

  ```vue
  <abcd-date-picker></abcd-date-picker>
  <abcd-table></abcd-table>
  ```

##### 4.method 方法命名命名规范

- 驼峰式命名，统一使用动词或者动词+名词形式

  ```javascript
  //bad
  go、nextPage、show、open、login
  // good
  jumpPage、openCarInfoDialog
  ```

- 请求数据方法，以 data 结尾

  ```javascript
  //bad
  takeData、confirmData、getList、postForm
  // good
  getListData、postFormData
  ```

- init、refresh 单词除外

- 尽量使用常用单词开头（set、get、go、can、has、is）

- **附：** 函数方法常用的动词:

  ```javascript
  get 获取/set 设置,
  add 增加/remove 删除
  create 创建/destory 移除
  start 启动/stop 停止
  open 打开/close 关闭,
  read 读取/write 写入
  load 载入/save 保存,
  create 创建/destroy 销毁
  begin 开始/end 结束,
  backup 备份/restore 恢复
  import 导入/export 导出,
  split 分割/merge 合并
  inject 注入/extract 提取,
  attach 附着/detach 脱离
  bind 绑定/separate 分离,
  view 查看/browse 浏览
  edit 编辑/modify 修改,
  select 选取/mark 标记
  copy 复制/paste 粘贴,
  undo 撤销/redo 重做
  insert 插入/delete 移除,
  add 加入/append 添加
  clean 清理/clear 清除,
  index 索引/sort 排序
  find 查找/search 搜索,
  increase 增加/decrease 减少
  play 播放/pause 暂停,
  launch 启动/run 运行
  compile 编译/execute 执行,
  debug 调试/trace 跟踪
  observe 观察/listen 监听,
  build 构建/publish 发布
  input 输入/output 输出,
  encode 编码/decode 解码
  encrypt 加密/decrypt 解密,
  compress 压缩/decompress 解压缩
  pack 打包/unpack 解包,
  parse 解析/emit 生成
  connect 连接/disconnect 断开,
  send 发送/receive 接收
  download 下载/upload 上传,
  refresh 刷新/synchronize 同步
  update 更新/revert 复原,
  lock 锁定/unlock 解锁
  check out 签出/check in 签入,
  submit 提交/commit 交付
  push 推/pull 拉,
  expand 展开/collapse 折叠
  begin 起始/end 结束,
  start 开始/finish 完成
  enter 进入/exit 退出,
  abort 放弃/quit 离开
  obsolete 废弃/depreciate 废旧,
  collect 收集/aggregate 聚集
  ```

##### 5.views 下的文件命名

- 只有一个文件的情况下不会出现文件夹，而是直接放在 views 目录下面，如 index.vue
- 尽量是名词,且使用驼峰命名法
- 开头的单词就是所属模块名字（workbenchIndex、workbenchList、workbenchEdit）
- 名字至少两个单词（good: workbenchIndex）（bad:workbench）

##### 6.props 命名

在声明 prop 的时候，其命名应该始终使用 camelCase，而在模板中应该始终使用 kebab-case

```vue
<!-- 不推荐 -->
<script>
props: {
  'greeting-text': String
}
</script>

<welcome-message greetingText="hi"></welcome-message>

<!-- 推荐 -->
<script>
props: {
  greetingText: String
}
</script>

<welcome-message greeting-text="hi"></welcome-message>
```

##### 7.vue 文件基本结构

```vue
  <template>
    <div>
      <!--必须在div中编写页面-->
    </div>
  </template>
  <script>
    export default {
      components : {
      },
      data () {
        return {
        }
      },
      mounted() {
      }，
      methods: {
      }
   }
  </script>
  <!--声明语言，并且添加scoped-->
  <style lang="scss" scoped>
  </style>
```

##### 8.多个特性的元素规范

多个特性的元素应该分多行撰写，每个特性一行。(增强更易读)

```vue
<!-- 不推荐 -->
<img src="https://vuejs.org/images/logo.png" alt="Vue Logo">
<my-component foo="a" bar="b" baz="c"></my-component>

<!-- 推荐 -->
<img
  src="https://vuejs.org/images/logo.png"
  alt="Vue Logo"
>
<my-component
  foo="a"
  bar="b"
  baz="c"
>
</my-component>
```

##### 9.元素特性的顺序

原生属性放前面，指令放后面

```vue
  - class
  - id,ref
  - name
  - data-*
  - src, for, type, href,value,max-length,max,min,pattern
  - title, alt，placeholder
  - aria-*, role
  - required,readonly,disabled
  - is
  - v-for
  - key
  - v-if
  - v-else-if
  - v-else
  - v-show
  - v-cloak
  - v-pre
  - v-once
  - v-model
  - v-bind,:
  - v-on,@
  - v-html
  - v-text
```

##### 10.组件选项顺序

```vue
  - components
  - props
  - data
  - computed
  - created
  - mounted
  - metods
  - filter
  - watch
```

##### 11.务必添加注释列表

- 公共组件使用说明
- 各组件中重要函数或者类说明
- 复杂的业务逻辑处理说明
- 特殊情况的代码处理说明,对于代码中特殊用途的变量、存在临界值、函数中使用的 hack、使用了某种算法或思路等需要进行注释描述
- 多重 if 判断语句
- 注释块必须以`/**（至少两个星号）开头**/`
- 单行注释使用//

##### 12.单行注释

注释单独一行，不要在代码后的同一行内加注释。例如：

```javascript
/*推荐*/

  // 姓名
  var name = “abc”;   

/*不推荐*/

  var name =”abc”; // 姓名    
```

##### 13.多行注释

```javascript
组件使用说明，和调用说明
      /**
      * 组件名称
      * @module 组件存放位置
      * @desc 组件描述
      * @author 组件作者
      * @date 2021年08月17日17:22:43
      * @param {Object} [title]    - 参数说明
      * @param {String} [columns] - 参数说明
      * @example 调用示例
      *  <hbTable :title="title" :columns="columns" :tableData="tableData"></hbTable>
      **/
```

##### 14.编码风格----ES6

1. 定义变量使用 let ,定义常量使用 const

2. 静态字符串一律使用单引号或反引号，动态字符串使用反引号

   ```javascript
     // 不推荐
     const a = 'foobar'
     const b = 'foo' + a + 'bar'
   
     // 可以接受
     const c = `foobar`
   
     // 推荐
     const a = 'foobar'
     const b = `foo${a}bar`
     const c = 'foobar'
   ```

3.解构赋值

- 数组成员对变量赋值时，优先使用解构赋值

  ```javascript
  // 数组解构赋值
    const arr = [1, 2, 3, 4]
    // 不推荐
    const first = arr[0]
    const second = arr[1]
  
    // 推荐
    const [first, second] = arr
  
  ```

- 函数的参数如果是对象的成员，优先使用解构赋值

  ```javascript
    // 对象解构赋值
    // 不推荐
    function getFullName(user) {
      const firstName = user.firstName
      const lastName = user.lastName
    }
  
    // 可以接受
    function getFullName(obj) {
      const { firstName, lastName } = obj
    }
  
    // 推荐
    function getFullName({ firstName, lastName }) {}
  ```

##### 15.拷贝数组

使用扩展运算符（...）拷贝数组。

```javascript
  const items = [1, 2, 3, 4, 5]

  // 不推荐
  const itemsCopy = items

  // 推荐
  const itemsCopy = [...items]
```

##### 16.箭头函数

需要使用函数表达式的场合，尽量用箭头函数代替。因为这样更简洁，而且绑定了 this

```javascript
 // 不推荐
  const self = this;
  const boundMethod = function(...params) {
    return method.apply(self, params);
  }

  // 可以接受
  const boundMethod = method.bind(this);

  // 推荐
  const boundMethod = (...params) => method.apply(this, params);
```

##### 17.模块

- 如果模块只有一个输出值，就使用 export default，如果模块有多个输出值，就不使用 export default，export default 与普通的 export 不要同时使用

  ```javascript
    // 不推荐
    import * as myObject from './importModule'
    // 推荐
    import myObject from './importModule'
  ```

  

- 如果模块默认输出一个函数，函数名的首字母应该小写。

  ```javascript
    function makeStyleGuide() {
    }
  
    export default makeStyleGuide;
  ```

  

- 如果模块默认输出一个对象，对象名的首字母应该大写。

  ```javascript
    const StyleGuide = {
      es6: {
      }
    };
  
    export default StyleGuide;
  ```

##### 18.指令规范

1. 指令有缩写一律采用缩写形式

   ```javascript
     // 不推荐
     v-bind:class="{'show-left'：true}"
     v-on:click="getListData"
   
     //推荐
     :class="{'show-left'：true}"
     @click="getListData"
   ```

2. v-for 循环必须加上 key 属性，在整个 for 循环中 key 需要唯一

   ```vue
     <!-- 推荐 -->
     <ul>
       <li v-for="todo in todos" :key="todo.id">
         {{ todo.text }}
       </li>
     </ul>
   
     <!-- 不推荐 -->
     <ul>
       <li v-for="todo in todos">
         {{ todo.text }}
       </li>
     </ul>
   ```

   

3. 避免 v-if 和 v-for 同时用在一个元素上（性能问题）

   以下为两种解决方案：

   - 将数据替换为一个计算属性，让其返回过滤后的列表

     ```vue
       <!-- 不推荐 -->
       <ul>
         <li v-for="user in users" v-if="user.isActive" :key="user.id">
           {{ user.name }}
         </li>
       </ul>
     
       <!-- 推荐 -->
       <ul>
         <li v-for="user in activeUsers" :key="user.id">
           {{ user.name }}
         </li>
       </ul>
     
       <script>
       computed: {
         activeUsers: function () {
           return this.users.filter(function (user) {
             return user.isActive
           })
         }
       }
       </script>
     ```

   - 将 v-if 移动至容器元素上 (比如 ul, ol)

     ```vue
       <!-- 不推荐 -->
       <ul>
         <li v-for="user in users" v-if="shouldShowUsers" :key="user.id">
           {{ user.name }}
         </li>
       </ul>
     
       <!-- 推荐 -->
       <ul v-if="shouldShowUsers">
         <li v-for="user in users" :key="user.id">
           {{ user.name }}
         </li>
       </ul>
     ```

##### 19.Props 规范

Props 定义应该尽量详细

```javascript
// 不推荐 这样做只有开发原型系统时可以接受
props: ['status']

// 推荐
props: {
  status: {
    type: String,
    required: true,
    validator: function (value) {
      return [
        'syncing',
        'synced',
        'version-conflict',
        'error'
      ].indexOf(value) !== -1
    }
  }
}
```

##### 20.其他

1. 避免 this.$parent
2. 调试信息 console.log() debugger 使用完及时删除
3. 除了三目运算，if,else 等禁止简写

## 8.webview与H5交互注意事项

1.页面为webview内嵌h5，所以编写时注意兼容性处理（慎用position:flex）。

2. h5与app的交互，请遵照[《app与h5交互文档》]()。

3. url地址在ios禁用中文，必须要使用请与ios开发沟通，单独做处理以免无法渲染页面。（IOS）

4. 时间格式渲染在ios上 请确认在创建 Date 对象时没有使用`new Date('2020-01-01')`这样的写法，iOS 不支持以中划线分隔的日期格式，正确写法是`new Date('2020/01/01')`。（IOS）

5. ios禁止使用confirm、alert等 系统保留关键字及方法。（IOS）

6. ios上加密url不要使用decodeURIComponent、encodeURIComponent等方法，没有对应的解密方法。（IOS）

7. ios给h5传值符号转义问题（+ 、- 、?）。（IOS）

8. h5在webview 点击事件会出现300毫秒延迟问题

   解决方案一：使用 touchstart 替换 click

   ```javascript
   el.addEventListener("touchstart",()=>{
   	console.log("touchstart")
   },false)
   ```

   ```vue
   <button @touchStart='handleTouchstart()'>点击</button>
   ```

   解决方案二：使用 fastclick 库

   ```javascript
   import FastClick from 'fastclick'	
   ```

9. input输入框问题 软键盘将页面顶起来、收起未回落问题

   Android 手机中，点击 `input` 框时，键盘弹出，将页面顶起来，导致页面样式错乱。

   移开焦点时，键盘收起，键盘区域空白，未回落。

   ```
   created(){
       var clientHeight = document.documentElement.clientHeight || document.body.clientHeight;
       window.onresize = function() {
           var nowClientHeight = document.documentElement.clientHeight || document.body.clientHeight;
           if (clientHeight - nowClientHeight > 60 ) {//因为ios有自带的底部高度
               //键盘弹出的事件处理
               document.getElementById("apply").classList.add("focusState");
           }
           else {
               //键盘收起的事件处理
           	document.getElementById("apply").classList.remove("focusState");
           } 
       };
   },
   ```

10. 

