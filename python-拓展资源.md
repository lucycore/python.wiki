打包工具：pyinstaller

python ssh服务器模版：paramiko
代码：pip install paramiko

<br>

<br>

python3 实现简单的下载<br>
from urllib import request<br>
url = "http://lucyx.cn/xz/install.exe"<br>
request.urlretrieve(url, r"C:\Users\l\Desktop\install.exe")

<br>

<br>

python 创建路径函数<br>
import os<br>
mblj = r'C:\python\sun36x64'<br>
os.makedirs(mblj)<br>

<br>

<br>

python判断文件是否存在<br>
import os<br>
os.path.exists("test_file.txt")<br>
返回True/False<br>

<br>

python判断文件夹是否存在<br>
import os<br>
os.path.exists(test_dir)<br>
返回True/False<br>

<br>

<br>

python实现解压压缩包<br>
import zipfile<br>
azip = zipfile.ZipFile('bb.zip')<br>
azip.extractall()<br>