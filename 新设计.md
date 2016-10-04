在一个叫another_object 的branch里面， halang解释器采用了一种新的实现方式，完全不同于以前，因为在halang里面，一切皆对象，所以底层实现里面，所有的类都继承自Object

# 基本类

```C++
class Object
{
protected:
	TypeId typeId;
	TypeFlag typeFlag;
public:
	inline TypeId GetTypeId() const { return typeId; }
	inline TypeFlag GetTypeFlag() const { return typeFlag; }
	virtual Object* GetPrototype() const = 0;
	virtual void Mark() {}
};
```

所有类都含有一个类型表示，就是TypeId，这个TypeId代表的只是在底层实现上的类，实际上用户没有办法感知，那么用户可以感知的类是什么？就是这个返回Object指针的虚函数GetPrototype 在halang里面，一个类也是一个Object，也可以说是先有Object才有类吧，应该说halang的类比较灵活，可以随便改变，打开和关闭。

# 实现

最终，所有的代码将会被打包成为一个函数，交给虚拟机执行，在halang里面，函数有两个形式，一个是C++的函数，另一种是通过CodeGen生成的指令集，可以借助虚拟机执行，而C++的函数则可以直接执行。其中的环境用的是一个叫做**ScriptContext**的类，这个类记录的当前的变量和环境，包括指令执行的编号，等等……