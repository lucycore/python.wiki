python 学习笔记 第六章


•input函数

    name = input("请输入你的名字")
    
• 多行提示可以先将提示写入变量，再输入给input函数input

    prompt = "你好！"
    prompt += "\n请输入你的名字"    //"+="符号用于添加字符串
    name = input(prompt)
    
•input函数获取数字

    age = input("you age")       //python输入的数字自动默认字符串
    age_0 = int(age)             //使用int()函数进行转换，将字符串转为数值
    
•求模运算符

    4 % 3 = 1         //用于求出余数的运算符
    5 % 3 = 2         //适用于判定是否为多少的倍数
    6 % 3 = 0
 
•注意！！！

python2.7 和 python3 中的input函数不一样！

在python2.7中 若要使用以上input函数内容

使用 "raw_input" 函数。

•while循环

    z = 0                       //while函数基本用法
    while z < 5 :
        z = z + 1

    z = ""                      //while函数，让用户选择退出循环
    while z != "q!":
    z = raw_input("请问您需要些什么？:")

•while循环，使用标志来退出循环

    active = true               //创建一个标志
    while active != false       //使用很多条件来改变标志

•使用break来退出循环

    break                       //直接插入到while循环中的缩进部分

•使用continue来返回到循环的开始

    continue                    //直接插入到while循环中，神奇的函数

••••••••••••••







