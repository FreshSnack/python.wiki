Welcome to the python wiki!

安装环境<br/>
python 3.6.0<br/>
安装tensorflow 
```cmd
pip install tensorflow
```
安装完成后import temsorflow报错<br/>
```txt
 import tensorflow as tf
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Python36\lib\site-packages\tensorflow\__init__.py", line 22, in <module>
    from tensorflow.python import pywrap_tensorflow  # pylint: disable=unused-import
  File "C:\Python36\lib\site-packages\tensorflow\python\__init__.py", line 52, in <module>
    from tensorflow.core.framework.graph_pb2 import *
  File "C:\Python36\lib\site-packages\tensorflow\core\framework\graph_pb2.py", line 6, in <module>
    from google.protobuf import descriptor as _descriptor
  File "C:\Python36\lib\site-packages\google\protobuf\descriptor.py", line 47, in <module>
    from google.protobuf.pyext import _message
ImportError: DLL load failed: 找不到指定的程序。
```
解决办法：<br/>
```cmd
pip install protobuf==3.6.0
```
原因：在自动安装了tensorflow时， protobuf安装的是最新版本3.6.1， 出现了不兼容的问题。<br/>
更换为 protobuf 3.6.0即可<br/>
安装pygame<br/>
直接安装
```cmd 
pip install pygame
```
安装出错<br/>
需要先下载wheel文件再安装，对于直接pip安装出错的都可以使用这种方式<br/>
下载wheel网站<br/>
[LFD]: https://www.lfd.uci.edu/~gohlke/pythonlibs/<br/>
直接搜索python下载对应版本的whl文件<br/>
然后再批评安装需要加上下载后的路径 
```cmd
pip install d:\download\pygame-1.9.4-cp36-cp36m-win_amd64.whl
```