打包工具：pyinstaller

python ssh服务器模版：paramiko
代码：pip install paramiko


python3 实现简单的下载<br>
from urllib import request<br>
jpg_link = "http://lucyx.cn/xz/install.exe"<br>
request.urlretrieve(jpg_link, r"C:\Users\l\Desktop\install.exe")
