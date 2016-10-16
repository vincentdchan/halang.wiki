# 类型

在蛤语言里面，一切都是对象，即使是基本类型：

- 空(Null)
- 小整数(Small Int)
- 双精度浮点数(Double)
- 布尔(bool)

基本类型在函数传递的时候是按照值传递的，而其他类型则是引用传递。哈语言有其他内置类型：

- 函数(Function)
- 字符串(String)
- 数组(Array)
- 字典(Dict)
- 类(Class)

自定义类型都是继承自字典(Dict)，由类(Class)类型生成。内置类型的prototype都是不可变的，但是可以更改，而自定义类型的prototype即可以改变，也可以更改