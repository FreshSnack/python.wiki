使用压缩包解压的方式安装python
完整配置了python的相关环境变量
运行python get-pip.py安装pip
使用pip得到报错" No module named 'pip' "
经过观察，运行python get-pip.py后python的安装目录（对于题主来说是"D:\z_tools\python-3.7.0"）多了文件夹Lib\site-packages，尝试将其中的pip目录复制到python的安装目录，再次运行pip命令，报错消失。

撤销复制，修改python安装目录下的python3x._pth文件，新添加一行Lib\site-packages。

再次运行pip命令，一切正常，问题解决。