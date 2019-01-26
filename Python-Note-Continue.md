把远程家目录下的Desktop/01.py文件 复制到本地目录下的01.py<br />
`scp -P port user@remote:Desktop/01.py 01.py`<br />
加上 -r 选项可以传送文件夹<br />
把当前目录下的demo文件夹复制到远程家目录下的Desktop<br />
`scp -P demo user@remote:Desktop`<br />
把远程家目录下的Desktop复制到当前目录下的demo文件夹<br />
`scp -P user@remote:Desktop demo `<br />
* -r ：若给出的源文件是目录文件，则scp将递归复制目录下的所有子目录和文件，目标文件必须为一个目录名。<br/>
* -P : 若远程SSH服务器的端口不是22，需要使用大写字母-P选项指定端口<br/>
注意：<br/>
scp这个终端命令只能在Linux或者Unix系统下使用，如果在Windows中，可以安装Putty,使用pscp命令行工具或者安装FileZilla使用FTP进行文件传输。<br/>
FileZilla<br/>
### 3.3 SSH高级（知道）
* 免密码登录
* 配置别名
1）免密码登录
