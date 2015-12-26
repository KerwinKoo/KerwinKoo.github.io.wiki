### python 文件复制:
```
shutil.copy(orig_log, rename_log)
```

### 清空文件内容 

```python
f.truncate() #注意：仅当以 "r+" "rb+" "w" "wb" "wb+"等以可写模式打开的文件才可以执行该功能。
```

### python 删除文件 

    os.remove()

### python 删除空目录： 

    os.rmdir()

### python 递归删除空目录： 

    os.removedirs()

### 递归删除目录和文件： 

```
import shutil 
shutil.rmtree()
```

### python 获取文件大小 

    os.path.getsize函数

### python 创建目录层： 

    if not os.path.exists(dirpath): os.makedirs(dirpath)

### python 获取文件最后修改时间：

```
import os,time

print time.ctime(os.path.getmtime(pathname))
```

### python 获取目录下文件列表：

    for filename in os.listdir(path):