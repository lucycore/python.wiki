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
        return full_name.title()        //使用return将值返回到hi函数

•将实参变得可选


••••••

