### 014 事件处理（已看完，笔记在代码中自寻复制）


### 013 Vue中的数据代理
通过vm对象（自己创建的）来代理data配置项对重中属性的操作（读、写）<br>
vm.data=vm._data;vm里的data配置项被存放在vm._data里<br>
当通过vm.name读取data中name属性时，vue会通过getter方法从vm._data中读取该值<br>
当通过vm.name="hello"修改name时，vue会调用setter方法修改vm._data中的值<br>
这就是数据代理，代理了vm._data中的数据，让开发人员可以直接使用vm.name而不是vm._data.name去读取或修改name的值<br>




### 012 数据代理
定义：通过一个对象代理另外一个对象中属性的操作（读、写）<br>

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

