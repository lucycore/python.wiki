Python 学习笔记 第九章


•读取整个文件

    with open('bee.txt') as xxx:  //打开名为bee.txt的文本，并将文本内的内容存入变量xxx
        beee = xxx.read()         //使用read()函数将文本所有内容存入beee
    //with as :函数用于python自动关闭文件，open()函数用于打开文件
    //open()函数括号中指定文件名或相对路径和绝对路径，文件名默认情况下要求和程序在同一个文件夹

•open函数路径

    hi = '/Users/lucy/Desktop/lucycore-python.wiki/hi.md' //将路径存入变量hi，要求是字符串
    with open(hi) as xxx:    //open可直接读取字符串，也可以使用变量hi进行读取
        beee = xxx.read()    //使用read()函数将文本所有内容存入beee
        print(beee)          //打印beee变量，如有空格等问题，可参考第一章笔记
    //相对路径要求必须在程序文件下一级

•逐行读取

    with open(hi) as xxx:    
        for hii in xxx:    //使用for in循环，一行一行读取xxx存入hii变量
            print(hii)     //打印hii变量

•创建包含文件各行内容的列表（一行为单位存入列表）

    with open(hi) as be:       //打开文件hi
        bee = be.readlines()   //使用readlines()函数，将be中的文本以一行为单位存入列表bee中
    for beebee in bee:      //将bee列表中的元素，依次导入beebee变量中
        print(beebee)       //进行打印beebee

•使用文件内容

    '''打开文件部分省略'''
    add = ''              //创建一个空的变量，存入空的字符串
    for beebee in bee:    //for in循环将bee列表中的值导入beebee变量
        add += beebee     //将beebee变量加入add空字符串中，解决空格问题参考第一章笔记
    print(add)      //打印add字符串
    提示：字符串转换数值使用int()函数

•含有百万的大型文件

    print(bee[:51] + '...')   //数量十分多时，可以使用列表切片，来防止终端长时间滚动

•检查文件中是否包含所需值

    birthday = '0531'     //将生日存入变量
    if birthday in add：  //判断字符串中是否有这个生日值
        print('yes!')   //真的打印yes
    else:
        print('no!')    //假的打印no

•替换文本内容

    hi = 'hawe'      //创建一个字符串
    hii = hi.replace('ha','bela')  //replace()函数来将 ha 替换为 bela 记得加引号和逗号
    print(hii）

•

•