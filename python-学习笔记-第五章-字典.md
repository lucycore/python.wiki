python 学习笔记 第五章


•字典的创建

    friend = {}                               //创建一个空的字典，注意是大括号！
    friend = {"ljx" : 14,"gyj" : "你好"}      //字典中创建“键-值” 最少一个“键-值”，支持中文！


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


•遍历列表中的一对值

    for key, value in my_games.items():      //声明两个变量key和value，使用items()函数将键和值存入变量之中。
        print(key)                           //打印key变量
        print(value)                         //打印value变量

重点！！！items()是一个函数，不要忘记填写

重点！！！pthon打印列表的方式并不是按照顺序打印的！！！


•遍历字典中的键和值，键，值函数

    for key, value in my_games.items():         //items() 重点！！！选定键和值
        print(key)                           
        print(value)                         

    for game_platform in my_games.keys():       //keys() 重点！选定键
        print(game_platform)
    
    for game_name in my_games.values():         //values() 重点！选定值
        print(game_name)
    

•keys()函数也可以使用来检查字典

    if "X-box" in my_games.keys():              //直接调用键


•按照顺序遍历字典中的键/值

    for game in sorted(my_games.keys())         //sorted()函数按照顺序打印键


•排除字典中的重复的值

    for game in set(my_games.values())          //set()函数过滤掉重复的值

•列表中嵌套字典

    hi_0 = {"1":"bale"}             
    hi_1 = {"w":"Hala"}                         //创建两个字典

    hi = [hi_0,hi_1]                            //将字典添加入列表之中


•在字典中储存列表

    hi = {
        "hi_0":[1,2,3]                          //字典中写入列表
        "hi_1":[4,5,6]     
    }


•在字典中储存字典

    user = {
        'dzj' = {
            'age':'16'
            }
        'wwb' = {
            'age':'15
            }
    }

