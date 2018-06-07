Python 运行问题解决方案


Python使用中文崩溃解决方案
加入以下代码
# # -*- coding:utf-8-*-

Python在Mac os环境下没有权限运行解决方案
加入以下代码
#!/usr/bin/env python

生成pyc代码
# python -m py_compile 文件目录

在创建类时python2.7版本需要在User()的括号中填写
# object
python3不需要


在 Windows 设置环境变量
在环境变量中添加Python目录：
在命令提示框中(cmd) : 输入 
# path=%path%;C:\Python 
按下"Enter"。
注意: C:\Python 是Python的安装目录。

<br>

<br>

<br>

你的设置没有问题。
<br>
请查看一下PATHEXT这个环境变量，这个变量告知系统用户没有输入扩展名时所需要尝试的扩展名。
<br>
比如PATHEXT=.exe;.py，你输入python后，系统会根据环境变量path里的路径查找python.exe、python.py。
<br>
exe是windows的可靠扩展名，在命令提示符中默认会搜索（我的猜测）。
<br>
如果PATHEXT中没有.exe（有“.”，记得加分号），就加上试试；如果没有PATHEXT，就新建一个。

<br>

<br>

<br>

windows终端无法显示中文，显示乱码。在print字串符后面添加
# .decode("utf-8").encode("gb2312")

<br>
<br>

<p>Linux centos7 开启端口指令：</p>
<h1>firewall-cmd --permanent --add-port=80/tcp</h1>
<p>"--add" 可以替换为 "--remove" 用于删除端口