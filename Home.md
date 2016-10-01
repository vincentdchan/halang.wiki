Welcome to the halang wiki!

我心中的Halang应该是什么样子的？ 本来我是想做一款类似JavaScript的语言，然后剔除掉Js中我不喜欢的语法特性，然后加上我喜欢的语法特性。开始写这门语言的时候我很迷茫，不知道从何下手，翻看过v8的源码，也似懂非懂，另一方面Lua和JavaScript的语法特性很像，而且代码也很容易读懂，于是很多方面都参考了Lua的设计，比如把最基本的Value设计成一个Union 加上一个Enum ，这个Union可以是double, int或者是指针。指针指向的有两种类型的对象，一种是Mutable的，一种是Immutable的对象。

## Immutable 对象

这类对象采用朴素的引用计数方法来执行垃圾回收，也就是说，对象里面内置Counter 当引用数下降为0 时，执行垃圾回收
比如：
 - Integer
 - Double
 - Simple String 符号字符串，这类字符串会内置地储存自己地Hash，需要用到hash 时随即返回
 - CodePack 一个Function的基础，用于底层，用户无法接触

## Mutable 对象

这类对象采用图着色地方法来进行垃圾回收，每当一个对象创建时，就会加入到VM的一个list里面，当创建的数量到达一定的时候，GC执行，对存在引用的对象进行Mark,随即将没有mark的对象进行回收。
比如
 - Big Integer 大整数，可以储存很大的整数
 - Array 数组
 - Dict 字典
 - Function 函数
 - String 字符串

## General Object 通用对象

以上大部分的对象为内置的对象，而用户也可以定义自己的对象，不过用户定义的对象会有所不同。当用户调用一个方法时，是动态的

```
obj.someMethod()
```
像上面这一句调用，Halang解释器会怎么做？会在obj的prototype里面找到someMethod这个函数，然后把obj自己当作this,和参数一起传入someMethod 这会使整个语言运行起来更慢，但是也更加灵活。

而用户要做的，只是定义整个所谓的prototype 怎样，是不是听起来和Js很像？那继承怎么办，只是prototype继承另一个prototype而已，非常简单。