python 学习笔记 第八章


•创建和使用类

    class User(object):       //创建一个名为User的类，重点！！！类的首字母大写！ *1*
	    '''描述'''            //创建一个描述，用于描述这个类是干什么的
	    def __init__(self,last_name,first_name):  //使用函数__init__(self)导入两个变量 *1*
		    self.first_name = first_name   //将name导入到self.name
		    self.last_name = last_name     //与上同理

	    def info(self):                    //创建函数导入self 固定必须
		    print('个人信息列表：')
		    print('姓：' + self.last_name)     //直接引用self.xxx函数 *1*
		    print('名：' + self.first_name)    //直接引用self.xxx函数

	    def hello(self):         //创建函数导入self   
		    print(self.last_name + self.first_name + '你好啊！')   //直接引用self.xxx函数

    hi = User('汪','文博','男','15','北京市东城区太阳宫')   //创建变量hi，存入整个类，输入实参
    hi.info()       //直接使用点记法触发
    *1*详细说明：__init__函数必须有self形参支持。
               self形参必须排在第一位，python会自动运行
               所有其他实参全部存入self，调用时都以self.开头。
    重点！！！python2.7版本需要在User()的括号中填写object，python3不需要