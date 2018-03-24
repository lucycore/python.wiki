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

windows终端无法显示中文，显示乱码。在print字串符后面添加
# .decode("utf-8").encode("gb2312")

django如遇到迁移模型外键错误

尝试在外键值后面添加

#  ,on_delete=models.CASCADE

django遇到迁移失败未迁移可以尝试输入

# python manage.py migrate 用于重构数据库结构

django运行时发生URL指定名称错误，在列表urlpatterns前加入（app的urls）

# app_name='应用名称' 

<br>
<br>
<br>
<br>

<p>Linux centos7 开启端口指令：</p>
<h1>firewall-cmd --permanent --add-port=80/tcp</h1>
<p>"--add" 可以替换为 "--remove" 用于删除端口