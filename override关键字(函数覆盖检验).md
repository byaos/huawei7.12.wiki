保证函数是虚函数，并且重写了基类的虚函数，如果子类函数和基类函数原型不一致（不会构成函数的覆盖，而是函数的重载了），就会产生编译警告。

这里首先说明函数的重载、覆盖、隐藏。
1. 重载是指不同的函数使用相同的函数名，但是函数的参数个数或类型不同。调用的时候根据函数的参数来区别不同的函数。
2. 覆盖（也叫重写）是指在派生类中重新对基类中的虚函数（注意是虚函数）重新实现。即函数名和参数都一样，只是函数的实现体不一样。
3. 隐藏是指派生类中的函数把基类中相同名字的函数屏蔽掉了。

隐藏”是指派生类的函数屏蔽了与其同名的基类函数，规则如下： 
1. 如果派生类的函数与基类的函数同名，但是参数不同。此时，不论有无virtual关键字，基类的函数将被隐藏（注意别与重载混淆） 
2. 如果派生类的函数与基类的函数同名，并且参数也相同，但是基类函数没有virtual关键字。此时，基类的函数被隐藏（注意别与覆盖混淆）

 override 仅在成员函数声明之后使用时才是区分上下文的且具有特殊含义；否则，它不是保留的关键字。使用 override 有助于防止代码中出现意外的继承行为。

以下示例演示在未使用override 的情况下，可能不打算使用派生类的成员函数行为。编译器不会发出此代码的任何错误。

class BaseClass
{
  virtual void funcA();
  virtual void funcB() const;
  virtual void funcC(int = 0);
  void funcD();
};
 
class DerivedClass: public BaseClass
{
  virtual void funcA(); // ok, works as intended
 
  virtual void funcB(); // DerivedClass::funcB() is non-const, so it does not
                        // override BaseClass::funcB() const and it is a new member function
                        //其实现的相当于是函数的重载而不是覆盖
  virtual void funcC(double = 0.0); // DerivedClass::funcC(double) has a different
                                    // parameter type than BaseClass::funcC(int), so
                                    // DerivedClass::funcC(double) is a new member function
                                    //其实现的也相当于函数的重载而不是覆盖
};

当使用 override时，编译器会生成错误，而不会在不提示的情况下创建新的成员函数。

class BaseClass
{
  virtual void funcA();
  virtual void funcB() const;
  virtual void funcC(int = 0);
  void funcD();
};
 
class DerivedClass: public BaseClass
{
  virtual void funcA() override; // ok
 
  virtual void funcB() override; // compiler error: DerivedClass::funcB() does not 
                                 // override BaseClass::funcB() const
                                 //函数类型不同，不会实现函数的覆盖
  virtual void funcC( double = 0.0 ) override; // compiler error: 
                         // DerivedClass::funcC(double) does not 
                         // override BaseClass::funcC(int)
                         //参数类型不同，不会实现函数的覆盖
  void funcD() override; // compiler error: DerivedClass::funcD() does not 
                         // override the non-virtual BaseClass::funcD()
                         //funcD()函数在基类中没有定义为虚函数，其无法实现函数的覆盖
};



