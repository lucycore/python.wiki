python 学习笔记 第五章


•字典的创建

    friend = {}                               //创建一个空的字典，注意是大括号！
    friend = {"ljx" = 14,"gyj" = "你好"}      //字典中创建“键-值” 最少一个“键-值”，支持中文！


•打印字典

    print(friend['ljx'])          //注意打印时，函数使用的是'[]'括号,注意添加冒号！


•访问字典中的值

    bl = friend["gyj"]           //建一个变量，赋值

•添加字典 键-值
    
    friend["hi"] = "你好！"       //添加一个新的“键“，赋值。
               
•修改字典中的值

    friend["hi"] = "啊哈哈！"     //再次赋值覆盖

•删除字典中的值

    del friend["hi"]

•由类似对象组成的字典

    my_games = {
	    "pc":"GTA5",
	    "mac_os":"final_cut_pro",
	    "ipad":"皇室战争",
	    "iphone":"皇权",
    }