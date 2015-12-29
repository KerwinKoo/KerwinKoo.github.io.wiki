# C++ set get 属性快捷定义宏

```cpp
#define SG_M(TYPE, M)\
public:\
  void set_##M( const TYPE& in_##M ) {\
    M##_ = in_##M;\
  }\
  TYPE M() {\
    return M##_;\
  }\
private:\
  TYPE M##_;
```
