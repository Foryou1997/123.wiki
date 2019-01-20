服务器操作系统（Linux服务器占有率高，配套软件多，免费 Windows Server付费占有率低)<br />
嵌入式操作系统（Linux)智能硬件，内核小，开源<br />
移动设备操作系统（iOS，Andriod(基于Linux))<br />
虚拟机：本质上是软件，安装在操作系统之上，可以模拟完整的硬件系统功能，运行一个完全隔离环境中的完整计算机系统。<br />
虚拟机提供一个模拟硬件环境，在上面可以按照任意操作系统。<br />
VMware Fusion  虚拟机软件<br />
Linux内核版本：内核是系统的心脏，是运行程序和管理硬件设备的核心程序。<br />
Linux发行版是为了开发系统的人设计的，是包含内核的。<br />
![](BASIC2(PYTHON)_files/1.png)常见的发行版本有：Ubantu Redhat Fedora openSUSE LinuxMint Debian Manjaro Mageia CentOS Arch
发行版有很多个，内核只有一个。<br />
Linux没有盘符的概念 只有文件夹：![](BASIC2(PYTHON)_files/2.jpg)，只有一个根目录，所有文件都在它下面；<br />
上图，home下面有三个目录，表示这台电脑在同一时间只能由三个用户使用。python目录下面的三个文件夹，这三个文件夹只属于python用户，该用户还可以根据自己的需要建立不同的文件夹。<br />
Linux关键目录：<br />
/：根目录<br />
/home：系统默认的家目录<br />
/etc:保存一写些配置文件<br />
/bin：可执行的二进制文件。绝大多数终端命令文件都保存在此文件夹下<br />
Linux终端命令：<br />
大量的服务器维护工作都需要安装SSH的客户端，远程登陆到服务器上，对服务器进行管理。<br />
Linux发行版本的命令大概有200多个，但是常用的命令只有十多个二十多个。<br />
小技巧：crtL+shift+= 可以放大终端窗口的字体显示。crtl+- 可以缩小终端窗口的字体显示<br />
常用的Linux命令的基本使用：<br />
序号	命令	对应英文	作用<br />
1	ls	list	查看当前文件夹下的内容<br />
2	pwd	print wrok directory	查看当前所在文件夹<br />
3	cd[目录名]	change directory	切换文件夹<br />
4	touch[文件名]	touch	如果文件不存在，新建文件<br />
5	makdir[目录名]	make directory	创建目录<br />
6	rm[文件名]	remove	删除指定的文件名<br />
7	clear	clear	清屏<br />
Linux 终端命令格式<br/>
01.终端命令格式：command [-options] [parameter]<br />
说明：<br />
command:命令名，相应功能的英文单词或者单词的缩写。[-options]:选项，可以用来对命令进行控制，也可以省略。parameter:传给命令的参数，可以是零个一个多个。[]代表多选，可以有可以没有<br />
02.查询命令帮助信息<br />
显示command命令的帮助信息：command --help<br />
查阅command命令的使用手册：man command.man是manual 的缩写<br />



