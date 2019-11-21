# 1、背景# 
elk确实很强大，数据存储能力、数据搜索能力、数据分析能力，最近越用越顺手了。
本篇只讲在不破解人家的xpack的情况下（破解是违法的、不得道的行为），实现相对的访问控制能力。
# 2、es问题# 
es有两个端口，http端口和transport端口，默认是9200和9300.在集群的情况下，可以在主机的iptables上去做配置，仅允许集群间互相访问transport端口，同时仅开放http端口给必要的服务，如自己写的应用程序、kibana。
# 3、kibana问题# 
kibana默认不用登陆直接访问，就进去了，但这样肯定不安全，这个时间再去iptables做源地址的限制，其实已经不靠谱了，毕竟终端的ip是动态的，也不方便。这个时候就可以借助nginx的能力，很不错。
# 4、通过nginx设置账号密码访问，反向代理kibana# 
## （1）安装nginx
这个网上教程很多，不在说了。yum安装各种以来包、官网下载nginx，tar -xzvf 解压，编译安装 ./configure --prefix=/opt/nginx_install，中间有报错，各种no found，以及最后还有nginx error log file:"/opt/nginx_install/logs/error.log" ，不好处理，最后网上一查，忽略就行了，直接make && make install.
然后进入sbin目录，./nginx 启动，打开就可以访问主页，安装成功。
## （2）配置账号密码
a、要安装yum  -y install httpd-tools，然后生成一个秘密：htpasswd -c /root/http/passwd user01，输入两次密码，ok，在/root/http目录下，有个passwd文件，格式为：user01:$apr1$DhlW8hIu$BXyCQ7hiEos1DiqgwEYcZ1
b、编辑nginx配置文件：

`server {`
   `listen 80;`
   `server_name  localhost;`
   `.......`
 
   `#新增下面两行`
   `auth_basic "Please input password"; #这里是验证时的提示信息 ******`
   `auth_basic_user_file /root/http/passwd;******`
 
   `location /{`
   `.......`
`}`

c、测试
启动nginx，打开之后弹出登陆框，输入账号密码，报错：500，服务区内部错误，他妈的，邪门了，搞了好久，不知道咋回事儿。运维好久不搞了，都忘记看日志了，后面恍然大悟，去看error的日志，发现问题：

`2019/11/21 17:05:35 [crit] 61018#0: *4 open() "/root/http/passwd" failed (13: Permission denied), client: `192.168.10.129, server: localhost, request: "GET / HTTP/1.1", host: "192.168.10.128"``
``2019/11/21 17:05:35 [crit] 61018#0: *4 open() "/root/http/passwd" failed (13: Permission denied), client: 192.168.10.129, server: localhost, request: "GET / HTTP/1.1", host: "192.168.10.128"``

提示没有权限？卧槽，去查看文件，读写都有，再测试，依然报这个错误；直接授权775权限，依然报这个错误，卧槽了，这tm什么情况？难道是因为该文件不在nginx目录下？还真tm是，把这个文件复制到nginx目录下，可以了！！！
如果输错密码则会报错：
2019/11/21 17:07:25 [error] 61921#0: *11 user "user01": password mismatch, client: 192.168.10.1, server: localhost, request: "GET / HTTP/1.1", host: "192.168.10.128"

（3）该配置反向代理了
这个就比较简单了
` location / {`
        `proxy_pass http://192.168.10.128:5601$request_uri;`
    `}`

这里注意不要写http://192.168.10.128:5601/app/kibana 这样的链接。而且nginx的配置文件，行末要用分号。
## （4）重启启动nginx、验证效果
访问http://192.168.10.128，输入账号密码，可以正常访问kibana。
关于https的问题，这个配置一下证书就行了。