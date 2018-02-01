python 学习笔记 第七章

•创建函数

    def hi():                //创建一个函数hi()
        print("hello!")      //函数中的内容

•向函数中传递信息

    def hi(name):                       //创建一个函数和变量（括号中的）
        print("hello! " + name)         //打印问候语句，添加名字变量

•调用函数和实参

    hi("段子杰")          //调用上面的hi()函数，并加入实参

•位置实参

    def hi(name,age):        //创建一个函数，并声明两个变量（逗号隔开）
        print("你好！你的名字叫做：" + name)    
        print("你今年" + age + "岁了")

    hi("段子杰","16")         //调用hi()函数，注意不要把实参位置写反

•关键字实参

    hi(age = '16',name = "段子杰")     //当知道形参是什么的时候，可以直接赋值，顺序就不再重要

•默认值

    def hi(name = 'xxx',age = '0'):        //创建函数时给两个变量一个初始值
        print("你好！你的名字叫做：" + name)    
        print("你今年" + age + "岁了")

•返回值return

    def hi(name):                       //创建一个函数和形参
        name_1 = name.title()           //将实参修改并存入另一个变量之中
        return name_1                   //使用return将值返回到hi函数

•将实参变得可选

    def hi(name,age):                   //创建一个函数hi，两个变量name和age
        if age:                         //重点！！！python中将非空字符串解读为true
            print(name + age)           //if age意思是判断age是否有字符串内容
        else:
            print(name)

•返回列表

    def hi(name,age):            
        user = {'namex':name, 'agex':age} //创建一个字典
        return user         //将字典返回到hi函数
    hix = hi('dzj','16')    //重点！！！将返回的hi函数的值存入hix变量
    print(hix)

•结合使用while和函数
 
    while True：          //进入while无限循环，没有设置推出条件
       name = raw_input('name')   //用户输入name存入name中
       age = raw_inout('age')     //用户输入age存入age中
       hi(name,age)      //调用上面的函数hi(),将两个变量输入

•传递列表

    names = ['dzj','wwb','zz']     //创建一个列表
    def hi(name):                  //创建一个函数和一个形参
        for namex in name:         //将name列表中的值迭代到namex中
            print('hello! ' + namex)
    hi(names)      //调用hi()函数，实参为names列表

•修改列表

    def hi(name):       //创建函数hi()
        while name:     //重点！！！whlie正在判断name列表中是否还有值，如果有则True 没有相反
            new_name = name.pop()   //重点！！！pop()函数正在删除列表中的值
                                    //所以此while循环并非无限循环

•禁止修改列表

    ls_name = names[:]     //将列表备份
    hi(ls_name)            //传入函数列表的副本

•传递任意数量的实参

    def eat(*food):        //重点！创建一个函数，使用*号把传入函数的值存入food元组
        print(food)        //打印food元组

•结合位置实参和任意数量实参

重点！！！任意数量实参必须在位置实参后面！

    def eat(sandwich,*qt):   //创建一个函数，位置形参在前，存为元组
        print(sandwich)      //打印
        print(qt)

•使用任意数量的关键字实参

    def user(name,age,**qt):       //重点！创建函数user，使用**qt来将输入值存入名为qt的字典
        users = {}                 //创建一个空的字典
        users['name'] = name       //给字典赋值
        users['age'] = age         //给字典赋值
        for k, y in qt.items():    //重点！！！使用forin循环将qt字典拆分，记得加入items()函数
            users[k] = y           //给字典赋值

重点！！！记得返回值和存入变量！！！！

•模块 导入整个模块

    import xxx  //使用import函数导入xxx.py的所有函数
    xxx.hi()    //使用点记法调用xxx中的hi函数

•导入特定模块

    from xxx import hi    //使用from import 来导入一个函数
    hi()                  //直接调用

•使用as建立别名

    import xxx as x       //在函数后面添加as 将xxx重命名为x
    from xxx import hi as h    //在函数后面添加as 将函数hi重命名为h

•导入模块中所有函数

    from xxx import *     //从xxx.py导入所有函数
    hi()                  //导入的函数可以直接调用

