python 判断文件和文件夹是否存在

```python
import os 
os.path.isfile('test.txt') #如果不存在就返回False 
os.path.exists(directory) #如果目录不存在就返回False
```