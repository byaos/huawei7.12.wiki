##用来声明当前文件的命名空间
例如：using namespace std;

## 取代typedef
能代替typedef给一个类型起一个别名，其次，其在模板编程的时候，将会比typedef更加的灵活。
比如：
template<typename T>using MapString = std::map<T,char*>;
MapString<int> numberedString;
在这里，我们“模板式”地使用了using关键字，将std::map<T,char*>定义为了一个MapString类型，之后我们还可以使用类型参数对MapString进行类型的实例化，而使用typedef将无法达到这样的结果。
* 例子1：对类型进行取别名
 using myIntVec = std::vector<int>;  
    void testUsing2()  
    {  
        myIntVec mvec = { 1, 2, 3, 4, 5 };//其只是对vector<int>起了一个别名，所以vector类型的各种操作仍然对其适用！
        mvec.push_back(123);  
        for (int num : mvec)  
            printf("--- num:%d\n", num);  
      
        std::cout << is_same < std::vector<int>, myIntVec>::value << std::endl; // 1  
    }

*例子2：模板化编程
 template <typename T>  
    using MapStr = std::map<T, std::string>;  //里面string为确定的，不确定的为T的类型，所以在实例化时要指明T的类型
    void testUsing3()  
    {  
        MapStr<int> intStrMap;  
        intStrMap.insert(make_pair(123, "aaa"));  
        intStrMap.insert(make_pair(456, "bbb"));  
      
        MapStr<std::string> strstrMap;  
        strstrMap.insert(make_pair("ccc", "ddd"));  
        strstrMap.insert(make_pair("eee", "fff"));  
    } 

## 使得父类同名函数在子类中以重载方式使用
“隐藏”是指派生类的函数屏蔽了与其同名的基类函数，规则如下： 
1. 如果派生类的函数与基类的函数同名，但是参数不同。此时，不论有无virtual关键字，基类的函数将被隐藏（注意别与重载混淆） 
2. 如果派生类的函数与基类的函数同名，并且参数也相同，但是基类函数没有virtual关键字。此时，基类的函数被隐藏（注意别与覆盖混淆） 
使用了using关键字，就可以避免1的情况，是的父类同名函数在子类中得以重载，不被隐藏 

using namespace std;    
class Base  
{  
public:  
    void menfcn()  
    {  
        cout << "Base function" << endl;  
    }  
  
    void menfcn(int n)  
    {  
        cout << "Base function with int" << endl;  
    }  
//private:   
//  void menfcn(std::string _name) {}//会让基类using时报不可访问的错  
};  
  
class Derived : private Base  
{  
public:  
    using Base::menfcn;//using声明只能指定一个名字，不能带形参表，且基类的该函数不能有私有版本，否则编译报错  
                       //using父类方法，主要是用来实现可以在子类实例中调用到父类的重载版本  
    int menfcn(int num)  
    {  
        cout << "Derived function with int : "<< num << endl;  
        return num;  
    }  
};  
 

https://blog.csdn.net/wangkai_123456/article/details/76145590