Python 学习笔记 第三章


第三章

For循环 迭代

    for yyy in xxx:

	    print(yyy)

            print(zzz)

x为列表名称，y为迭代使用而创建的变量

如需循环附加语句如print(zzz)，记得缩进


•
生成数字

    for xxx in range(1,6):

	    print(xxx)

x为变量的名称，range为函数名称

(1,6)中1,6为从1开始到6结束，并不打印6


•
    xxx = list(range(1,6))

x为函数所创建的列表，list为创建列表的函数

输入函数中的值和以上相同

用法演示拓展

    for a in list(range(1,6))：


•
对数字列表进行简单统计

    min(xxx)列表中的最小值

    max(xxx)列表中的最大值

    sum(xxx)列表中的总和


•
重点！列表切片

    print(xxx[0:3])从索引0执行到3

    print(xxx[0:])从索引0执行到尾

    print(xxx[:3])从索引头执行到3

    print(xxx[:])从索引头执行到尾

x为列表名称


•
重点！复制整个列表

    xxx = xxx[:]

x为列表名称


•
元组的定义

    xxx = (20,30,40)

    print(xxx[0])

x为生成的元组名称，（）为元组的格式

print(xxx[0])打印和for in循环等函数使用方式和列表相同


•
重定义元组

    xxx = (50,60,70)

x为元组名称，括号中的数字为修改的新值
