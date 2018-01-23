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


lucycore
