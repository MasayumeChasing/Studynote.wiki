### 012 ....

### 006---分析Hello案例
容器与实例一一对应：一个vue实例只能渲染一个容器
真实开发中只有一个vue实例，并且会配合组件一起使用

### 007---模板语法
插值语法
指令语法

### 008---数据绑定
**单向绑定**：v-bind ，vue实例数据的改变能影响页面上数据的改变，反之不能 v-bind：value  简写  ：value
**双向绑定**：v-model，vue实例数据和页面上的数据会随着对方改变而改变，v-model只能用在表单类（输入类元素）元素中,ru input select
v-model：value  简写 v-model


### 009---el和data的两种书写模式
后期data一定是函数式写法

### 010--理解mvvm
data中所有的属性，最后都出现在了vm身上，
vm上所有的属性，及Vue原型中所有的属性，在vue模板中都能够直接使用

### 011--数据代理
Object.defineProperty()的作用就是直接在一个对象上定义一个新属性，或者修改一个已经存在的属性<br>
当读取新属性时,Object.defineProperty 的get（）方法会被调用，且返回值时就是这个新属性的值<br>
当修改新属性的值时，Object.defineProperty 的set（value）方法会被调用，且返回值就是这个新属性的值<br>

