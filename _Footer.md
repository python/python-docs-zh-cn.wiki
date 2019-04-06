关于更新流程的补充：

Travis CI编译过程中出现错误，退回Transifex修改的处理

1.在travis-ci编译错误时，点击提交记录的“红叉--Details”或者“红色的failed” ,进入编译日志

2.在job log，找到红色显示的错误行（一般是这样）：

__/home/travis/build/python/cpython/Doc/library/argparse.rst:543: WARNING: inconsistent term references in translated message. original: [':meth:`~ArgumentParser.parse_args`', ':class:`ArgumentParser`', ':ref:`recognizes abbreviations <prefix-matching>`'], translated: [':class:`ArgumentParser`', ':meth:`~ArgumentParser.parse_args`']__

3.记下“WARNING”前面的数字“543”，以及rst文件名称“/library/argparse.rst”

5.到github对应的分支中（比如3.7-staging），打开“/library/argparse.po”，查找刚刚记录的数字“543”（rst的行号）

通常会有这样单独的一行

#: ../../library/argparse.rst:543  （此时argparse.po的行号不是543）

下面紧接着两段

msgid "Tutorial ......"

msgstr "教程....."

6.返回Transifex，打开资源“library--argparse”，然后复制并查找上面msgid中的关键字，就能准确定位到问题行（此时library--argparse的行号，即不是rst的行号543，也不是argparse.po的行号）

整个过程中：几个地方的行号不通用、文件目录名只能按相似匹配。

有时候复制第2步中 WARNING msg的关键字，直接跳到第6步，就可以查找到问题行；（有时候会匹配到多行）

然而有时WARNING msg很模糊，没有给出关键字，就只能按上面的办法定位

（没法传图，文字版将就看下吧）