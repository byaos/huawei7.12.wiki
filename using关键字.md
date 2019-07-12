* 取代typedef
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

