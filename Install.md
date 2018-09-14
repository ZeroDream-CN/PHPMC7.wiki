## PHPMC 7 安装教程
您可以在这里下载 Windows 一键运行版本：https://pan.baidu.com/s/1oCjXPRyLUIIrsgENnG-wfg 密码: 1ywq

使用 Nginx + PHP 5.6 + Mariadb 10.1，基本上下载下来双击就能用，无需另外配置，已经安装好了。

以下是一键环境信息：

> **端口信息**<br>
> &nbsp;&nbsp;Nginx 端口：80<br>
> &nbsp;&nbsp;Mariadb 端口：33060<br>
> &nbsp;&nbsp;PHP-Cgi 端口：9005<br>
> **数据库信息**<br>
> &nbsp;&nbsp;Mariadb 用户名：root<br>
> &nbsp;&nbsp;Mariadb 密码：phpmc7<br>
> &nbsp;&nbsp;Mariadb 数据库：phpmc7<br>
> **后台用户信息**<br>
> &nbsp;&nbsp;管理员用户名：admin<br>
> &nbsp;&nbsp;管理员密码：admin<br>
> &nbsp;&nbsp;管理员邮箱：admin@example.com<br>

**服务器要求**

| 项目 | 所需值 |
| ------ | ------ |
| PHP 版本 | 5.5+(支持PHP 7) |
| MySQLi | 需要 |
| OpenSSL | 需要 |
| GD库 | 可选 |
| MCrypt | 可选 |
| MBString | 需要 |
| Socket | 需要 |
| Curl | 需要 |
| 数据库 | MySQL 5+ / Mariadb 10+ |
| 网站目录 | 可读写，权限 755 |
| 系统平台 | Windows / Linux |

**使用 VPS 或者独立主机部署网页端**
1. 如果是 Windows 的服务器，可以使用 [phpStudy 一键环境包](http://www.phpstudy.net/phpstudy/phpStudy20161103.zip)
2. 安装完 phpStudy 后，打开，单击“其它选项菜单” > “网站根目录”
3. 复制所有解压出来的文件到网站根目录
4. 打开 `http://你的域名/` ，此时应该会自动进入安装程序
5. 按照提示安装，然后开始使用吧~
6. 如果是 Linux 服务器，可以试试这个命令（把你的数据库密码改成你想设置的密码）：`wget http://mirrors.linuxeye.com/oneinstack-full.tar.gz && tar xzf oneinstack-full.tar.gz && ./oneinstack/install.sh --nginx_option 1 --php_option 7 --phpmyadmin  --db_option 5 --dbinstallmethod 1 --dbrootpwd 你的数据库密码 --reboot`
7. 然后它就会全自动开始安装 LNMP 了，安装完 OneinStack 后将会重启，重启完输入 `cd /data/wwwroot/default/` 定位到网站根目录
8. 通过 SFTP 将网页文件上传到这个目录
9. 打开 `http://你的域名/` ，此时应该会自动进入安装程序
10. 按照提示安装，然后开始使用吧~

**使用虚拟主机部署网页端**
1. 打开 FTP 软件，推荐用 Windows 资源管理器自带的就行了，地址栏输入 `ftp://服务器地址/` 回车
2. 将 PHPMC 7 所有的网页文件复制
3. 进入虚拟主机网站根目录，一般就是登陆上去以后的默认文件夹或者是 WWW、Web 文件夹
4. 粘贴上去，或者直接鼠标拖进去（嗯，很简单）
5. 打开 `http://你的域名/`，此时应该会自动进入安装程序
6. 按照提示安装，然后开始使用吧~

**安装 Daemon**

这个就非常简单了，上面下载的 Daemon，解压出来以后，放进任意文件夹。

编辑 run-windows.cmd，按照里面的提示修改参数，然后双击 run-windows.cmd 运行即可。

Linux 用户配置方式同上，请运行 run-linux.sh

Daemon 本身是不支持 SSL 的，但是您可以通过 Nginx 等软件反向代理 Daemon，使其支持 https 请求，更加安全。

大部分浏览器都会因为安全设置禁止 https 页面进行 AJAX 请求非 https 地址。

**已知问题：**FTP 默认运行在 2121 端口，而且不能改，这个问题等下一个版本更新吧233
