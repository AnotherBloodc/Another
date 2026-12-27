# vue2

# 基本

> 因为vue不需要操控DOM，所以代码量比常规JS少的多

## vue概念

> vue的官网说：vue是一套用于**构建用户界面**的**渐进式 框架**
>
> 构建用户界面：**基于数据构建**用户看到的**页面**
>
> 渐进式：允许vue的使用者，学一点就可以投入使用，用一个小功能替换掉js的一个小功能，而不是学完整个vue才能投入使用
>
> 框架：一套能够解决企业需求的解决方案

## 创建vue实例

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<!--创建vue容器，初始化渲染-->
<body>
<!--1.准备vue容器，写上用于渲染的代码逻辑-->
<div id="app">
    <!--使用模板语法将数据渲染出来-->
    {{ msg }}
</div>
<!--2.引入开发版本的vue包 - 包含完整的注释和警告 -->
<script src="https://cdn.jsdelivr.net/npm/vue@2.7.14/dist/vue.js"></script>

<!--3.创建实例，引入vueJS包后，全局就会有vue构造函数-->
<script>
    /* vue构造函数 */
    const app = new Vue({
		//4.指定配置项
        //通过el配置选择器，来配置管理哪个容器，el: '#app' 表示只对id为app的容器生效
        el: '#app',
        //通过Data提供数据,可以在页面中使用模板语法来渲染出数据
        data: {
            msg: 'dacu'
        }
    })
</script>
</body>
</html>
```

### 总结

1. 准备容器
2. 引入vue-开发/生产 版本
3. 创建vue实例new Vue();
4. 指定配置项，渲染数据
   1. el：指定挂载点
   2. data：提供数据

## 插值表达式

> 插值表达式是vue的一种模板语法，通过插值表达式可以将data中的数据渲染进容器中
>
> ![image](image-20231213173552-bfqe6qi.png)>>> ![image](image-20231213173653-qb2w5gb.png)>>>​![image](image-20231218083546-n4npi5l.png)

1. 作用：利用表达式进行插值，渲染进页面中，**表达式**是一段可以被求值的代码，通过JS引擎计算出一个结果

   只有是能够得出一个结果的都是表达式

   > money * 10
   >
   > princ > 10 ? "感谢" : "球球"
   >
   > obj.name
   >
   > arr[0]
   >
   > fn()
   >
   > obj.fn()
   >

2. 语法：表达式，将表达式用于vue的模板语法

   ```html
       {{ money }}
       {{ princ > 10 ? "感谢" : "球球" }}
       {{ obj.name }}
       {{ arr[0] }}
       {{ fn() }}
       {{ obj.fn() }}
   ```

   > 注意
   >
   > 使用的表达式里的值都必须要在data里声明
   >
   > 不能在插值表达式里写如'if'，'for'等非表达式代码
   >
   > 在html的标签属性中，不能使用表达式插值：`<p title="{{ name }}">`这种是无效写法
   >

## vue核心特性：响应式

> 除了一些基础的模板渲染，vue还做了大量工作
>
> 比如：数据的**响应式处理**，也就是**数据变化**，**视图就自动更新**

> ![image](image-20231218143726-lxtsdxl.png)>>>![image](image-20231218143737-44jwig4.png)>>>![image](image-20231218143804-1xbcp4p.png)

此时修改data的name数据，它对应的视图，也就是 `{{ name }}` 会立刻更新，不需要任何操作，这就是响应式

### **访问** or **修改**data数据

> data的数据最终都会添加在 app 里面 ![image](image-20231218144410-w1xy2t0.png),所以通过实例名.属性名就可以访问

#### 访问

使用 "实例.属性名" 来访问

#### 修改

使用 "实例.属性名" = "值" 进行修改

可以在控制台中输入指令来测试，也可以作用于数值类型的表达式

![image](image-20231218145030-et1i5de.png)

![image](image-20231218145222-7vdlwrz.png)

> 数据变化，视图自动更新
>
> vue的低层还是有Dom操作的，只不过vue封装了这些操作，我们只需要考虑数据就行了
>
> ![image](image-20231218145457-rdv0lhu.png)
>
> 聚焦于数据 >>> 用数据驱动视图
>
> 既然使用vue了，那主要关注于核心业务逻辑，根据业务逻辑修改数据即可

## 浏览器vue插件

![image](image-20231218150020-mx5math.png)

在插件中搜索vue就可以找到，这里可以更加方便的访问和修改vue的数据

## vue指令

> vue会根据不同的指令，针对标签实现不同的功能，vue指令就是在标签中，带有 **v- 前缀 ** 的特殊属性，如 `<div `​​<u>​`v-html="str"`​</u>​​`> </div>`
>
> 在指令中调用data数据可以直接使用，无需添加this

#### v-html：动态设置元素的 **innerHTML**(一段html代码)，也可以用表达式作为值

- 语法：写在标签里面，`<a v-html = "表达式" />`

- 原理：大概是设置innerHTML这个属性吧

- 用法：在data里定义一个值，内容是一段<a>标签，在容器内使用v-html，将值设置为Data里的值

  ![image](image-20231219150819-1l0b7xd.png)

- 效果

  ![image](image-20231219150948-c1it5x0.png)

#### v-show：控制元素的显示隐藏

- 语法：`<a v-show = "true/false"/>`​，对应着 **显示/隐藏 ** 也可以用布尔类型的表达式表达
- 原理：操作 css 的 display 来控制元素的显示隐藏
- 用法：需要频繁的显示隐藏的地方可以用，因为v-show只是修改css，没有冗余代码

#### v-if：控制元素的显示隐藏（条件渲染）

- 语法：`<a v-show = "true/false"/>`​，对应着 **显示/隐藏 ** 也可以用布尔类型的表达式表达
- 原理：隐藏时在底层删除元素节点，显示时在底层创建元素节点
- 用法：广告，用户点x就会关闭的地方，该删的地方就删，优化代码冗余

- > v-show和v-if虽然效果一样的，但实现方法不一样，需要在合适的场景使用合适的方法
  >
  > ![image](image-20231218154005-fb1pyae.png)![image](image-20231218154029-n967ima.png)
  >
  > vie为false时页面就空了，但是在控制台内可以看到v-show只是设置display为none
  >
  > ![image](image-20231218154128-k113vof.png)![image](image-20231218154234-s3xipo7.png)
  >

v-else

#### v-else，v-else-if：辅助if进行判断

> `v-else`​​ 元素必须紧跟在带 `v-if`​​ 或者 `v-else-if` 的元素的后面，否则它将不会被识别。
>
> `v-else-if`​​​类似于 `v-else`​​​，`v-else-if`​​​ 也必须紧跟在带 `v-if`​​​ 或者 `v-else-if` 的元素之后。

语法：v-if和v-else-if的值都是一个布尔类型的表达式，而v-else后面什么都不用改

```java
<div id="app">
	<!--this指当前实例-->
	<!--if：如果，else:否则-->
    <div v-if="fas === 0">么</div>
    <div v-else>浦</div>

	<!--if：如果，else:否则，else-if：否则如果-->
    <div v-if="fens > 60 && fens < 70">啊？</div>
    <div v-else-if="fens > 70 < fens && fens < 80">额？</div>
    <div v-else-if="fens > 80 < fens && fens < 90">诶？</div>
    <div v-else>嗯？</div>
	<!--65大于60，小于70，输出：啊？-->
</div>

<script>
    const app = new Vue({
        el: "#app",
        data: {
            fens: 65,
            fas: 1,
        }
    })
</script>
```

原理：就是java的条件判断

#### v-on:事件名：注册语句

> 有两种使用方法，内敛语句和methods

1.内敛语句语法：`<a v-on:事件名="内敛语句" />`

内敛语句用法

```html
<div id="app">
	<!--给按钮加上点击事件(click),然后指定需要执行的代码-->
    <button v-on:click="ind--">-</button>
    <span>{{ ind }}</span>
	<!--可以作用与各种事件-->
    <button v-on:mouseenter="ind++">+</button>
</div>

<script>
    const app = new Vue({
        el: "#app",
        data: {
            ind: 100,
        }
    })
</script>
```

> 可以将`v-on:`​替换成`@`​,比如`v-on:click`​可以写成`@click`

效果：-按钮会减1，＋按钮会加1

![image](image-20231221161212-1wzck8o.png)

2.methods语法：`<a v-on:事件名="函数名" />`

methods用法

```html
<div id="app">
	<!--调用ssa函数并传一个布尔类型的参数-->
    <button @click="ssa(true)">true</button><!--true按钮显示-->
    <button @click="ssa(false)">false</button><!--false按钮隐藏-->
    <div v-show="ads">
        wasdd
    </div>
</div>

<script>
    const app = new Vue({
        el: "#app",
        data: {
            ads: false,
        },
        methods: {
			//接受变量后赋值。可以是各种类型
            ssa(aaa) {
                this.ads = aaa;
            }
        }
    })
</script>
```

效果：点击不同的按钮来控制显示隐藏

![image](image-20231221161041-7qett18.png)

> **注意：**  this指当前的vue实例，在methods中推荐使用this来调用当前实例的变量，这样你改实例名字后都不影响使用

#### v-for：重复渲染当前的标签

语法：`<a v-for="(item，index) in booKsList" />`​，`booKsList`​是需要遍历的数组，`item`​是`booKsList`里的每一项，index是下标

用法

```html
<div id="app">
    <ul>
		<!--item和index这些名字可以随便更改-->
        <li v-for="(item,index) in dafgc">
            {{item.id}}
            {{item.name}}
        </li>
    </ul>
</div>

<script>
    const app = new Vue({
        el: "#app",
        data: {
            dafgc:[
                {id:1,name:"a"},
                {id:2,name:"b"},
                {id:3,name:"c"}
            ]
        }
    })
</script>
```

效果：![image](image-20231220160606-wk33rem.png)

#### v-bind：动态设置标签的属性

语法：`v-bind:属性名="表达式"`​；可以简写为`:属性名="表达式"`

用法

```html
<div id="app">
    <img v-bind:src="url1" v-bind:alt="alt1">
    <img :src="url2" :alt="alt2">
    <img src="D://This/File/Pictures/Saved Pictures/你我他.jpg" v-bind:alt="alt3">
</div>
<script>
    const app = new Vue({
        el: "#app",
        data: {
            url1:"D:\\This\\File\\Pictures\\Saved Pictures/边缘行者.png",
            url2:"D://This/File/Pictures/Saved Pictures/Lain.png",
            alt1:"边缘行者",
            alt2:"Lain",
            alt3:"你我他",
        }
    })
</script>
```

## 安装

安装：`npm install vue@^2`

查看版本：`vue -V`

运行：`npm run serve`

## 目录结构

![image](image-20231016171658-xgtnn06.png)

根目录

- node_modules：当前项目所有依赖，打包项目时可通过删除来节约时间，使用时可以通过package.json重新下载​

- public
  - favicon.ico：vue图标文件
  - index.html：vue项目自带的默认页面
- src
  - assets：静态资源文件，img，css，js
  - components：小组件
  - views：视图组件
  - App.vue：项目的入口，根组件
  - main.js：全局脚本文件（项目的入口）
  - router.js：路由脚本文件（配置路由 url链接 与 页面组件的映射关系）
  - store.js：仓库脚本文件（vuex插件的配置文件，数据仓库）
- package.json：项目配置文件，记录了项目需要的依赖

## vue-cli

> 用于创建vue项目的工具，能够快速创建vue项目

安装：`npm install -g @vue/cli`​ or `yarn global add @vue/cli`

查看版本：`vue -V`​ or `vue --version`

‍

‍
