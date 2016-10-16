#面向对象

在Halang里面，面向对象采用prototype实现，一些都是对象，prototype的类型一般为字典(Dict),字典是一个内置对象。

我们假设 a是一个整型(Integer)，Halang里面已经内置了整型的prototype
```
a + 1
```
上面这个表达式等价于下面
```
a.__add__(1)
```
整型的prototype里面包含了__add__函数，所以上式，可以计算出a和1的和，因此，你也可以取得整型的prototype，并进行修改，从而Override掉默认的加法，这是Halang强大的一个地方
