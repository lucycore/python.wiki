Python 学习笔记 第二章


第二章

列表创建

    hi = ["duanzijie","zhaokeer","lijiaxi"]

提取方法

    print(hi[0])

实用语句

    print(hi[-1]) 直接打印倒数第一个索引


•
重点！在列表中添加元素

    xxx.append(“yyy”) 

x为列表名称，y为加入的元素

直接加入到列表末尾


•
在列表中插入添加元素

    xxx.insert(0,”yyy”)

x为列表名称，y为加入的元素，0为插入的列表索引

可插入任何位置


•
删除列表中的元素del

    del xxx[0]

x为列表名称，0为删除的列表索引


•
重点！弹出列表中的元素pop

    xxx = yyy.pop(0)

x为新建立的变量，y为列表名称，0为列表的索引，可以不填写索引，默认最后的索引


•
根据值删除列表中的元素

    xxx.remove(yyy)

x为列表名称，y为元素的值

如需要继续引用可先声明变量储存


•
根据字母整理列表函数

    xxx.sort()

    xxx.sort(reverse=True)

x为列表名称，(reverse=True)相反顺序


•
根据字母暂时整理列表

    print(sorted(xxx))

    print(sorted(xxx,reverse=True))

x为列表名称，(reverse=True)相反顺序


•
完全反转列表排序

    xxx.reverse()

x为列表名称，如需恢复原先排序，再次执行函数即可


•
检测列表内有几个元素

    len(xxx)

x为列表名称，打印等操作print(len(xxx))
