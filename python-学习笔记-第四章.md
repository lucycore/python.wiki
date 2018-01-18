python 学习笔记 第四章


函数列表

•
if函数格式

    if xxx == xxx:
       print("true")
    else:
       print("false")

注意缩进，“==”是等于


•
if函数逻辑运算符

    if xxx != xxx:
        print("true")
    
!=不等于


•
if比较数字

    if xx == xx 等于
    if xx < xx 小于 
    if xx <= xx 小于等于
    if xx > xx 大于
    if xx >= xx 大于等于


•
if函数检查多个条件

    if xxx == yyy and aaa == bbb:
        print("true")

    if (xxx == yyy) or (aaa == bbb):
        print("true")

and=必须所有条件全部达成返回值true，or只要有一个条件达成返回值true,括号仅仅是为了可读性。


•
if函数检查特定值是否在列表内

    if xxx in yyy:
        print("true")

    if xxx not in yyy:
        print("true")

x为要检查的值，y为列表名称。

in为值在其中，not in为值不在其中。


•
布尔值的类型

    yes = true
    no = false


•
if-elif-else 结构

    age = 16  
    
    if age < 12:
	    print("十分抱歉，我无法向您提供服务，因为您未满12岁，无法承担任何责任")
	
    elif age < 16:
	    print("您好！您未满16岁，只可以承担民事责任")

    elif age < 18:
	    print("您好！您未满18岁，可以承担民事责任和部分刑事责任")
	
    else:
	    print("恭喜您，可以去准备准备棺材，躺进去了")

age为年龄，elif可添加很多个判定条件。更多情况可省略else。


•
连续if函数测试多个条件
    
    hi = ["gyj","zz"]

    if "gyj" in hi:
    	    print("\n列表名单内有宫逸君")

    if "wwb" in hi:
	    print("\n列表名单内有汪文博")

    if "zz" in hi:
	    print("\n列表名单内有朱紫")

判断列表中是否有指定名称。

•
•