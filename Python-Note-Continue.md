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
1）免密码登录<br/>
步骤<br/>
* 配置公钥：执行ssh-kengen 即可生成SSH钥匙，一路回车即可
* 上传公钥到服务器：执行ssh-copy-id -p port user@remote,可以让远程服务器记住我们的公司
* 示意图：文件夹
非对称加密算法：使用公钥加密的算法，使用私钥进行解密，使用私钥加密的数据，需要使用公钥解密。<br/>
2)配置别名<br/>
每次都输入port user remote ，时间久了会觉得很麻烦。配置别名可以让我们进一步偷懒，譬如用 scp mac来代替一长串。<br/>
在~/.ssh/config 里追加以下内容：<br/>
Host mac<br/>
     Hostname ip地址<br/>
     User itheima<br/>
     port 22<br/>
保存之后就可以用 ssh mac 登录了。<br/>

