# python C/C++ 字符串交互：


python 与 C++的string，需要调用`string.c_str()`函数转成`char*`型，然后再用python 与 C char*的转换

python 与 C char*的转换：

```python
mport ctypes		#ctypes的应用

libc = ctypes.cdll.LoadLibrary(your_so)
func = libc.your_func
func.restype = ctypes.c_char_p # 指定c函数返回类型，默认是整形 

ret = func(...) # 此处ret便是python str或者None（c函数返回null的时候）

```


