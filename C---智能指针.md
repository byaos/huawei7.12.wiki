## 为什么要使用智能指针
c++的内存管理是让很多人头疼的事，当我们写一个new语句时，一般就会立即把delete语句直接也写了，但是我们不能避免程序还未执行到delete时就跳转了或者在函数中没有执行到最后的delete语句就返回了，如果我们不在每一个可能跳转或者返回的语句前释放资源，就会造成内存泄露。
使用智能指针可以很大程度上的避免这个问题，因为智能指针就是一个类，当超出了类的作用域是，类会自动调用析构函数，析构函数会自动释放资源。

因此智能指针的设计思想总结起来就是：将基本类型指针封装为类对象指针（这个类肯定是个模板，以适应不同的基本类型的需求），并在析构函数里编写delete语句删除指针指向的内存空间。

例如对于下面的代码：
void remodel(std::string & str)
{
    std::string * ps = new std::string(str);
    ...
    if (weird_thing())
        throw exception();
    str = *ps; 
    delete ps;
    return;
}
上述代可能会造成内存的泄露，因为如果跑去执行异常，将不会释放这个申请的内存。但是当使用智能指针时,如下所示：
# include <memory>    //智能指针所在的头文件
void remodel (std::string & str)
{
    std::auto_ptr<std::string> ps (new std::string(str))；
    ...
    if (weird_thing ())
        throw exception()； 
    str = *ps； 
    // delete ps； NO LONGER NEEDED不再需要这段代码
    return;
}

## C++智能指针介绍
STL给我们提供了四种智能指针：auto_ptr、unique_ptr、shared_ptr和weak_ptr（不讨论）










智能指针：
https://www.cnblogs.com/lanxuezaipiao/p/4132096.html
https://www.cnblogs.com/TenosDoIt/p/3456704.html
make_unique:
https://blog.csdn.net/Jxianxu/article/details/72859800
https://blog.csdn.net/u013096864/article/details/70767874