对于一个完全不知道java如何编成和运行的人，装一次别人写几行就能看明白的CacheCloud安装也是不易呀。

1。centos 7最小化安装。
2。关闭防火墙，或者打开相应的端口，因为是内部安装，所以我选择关闭。
>          #systemctl stop firewall
>          #systemctl stop firewalld.service
>          #systemctl disable firewalld.service
3。下载CacheCloud
>         #yum install git 
>         #git clone https://github.com/sohutv/cachecloud.git 
4。安装mysql
        手动添加yum源
>         #vi /etc/yum.repos.d/mysql.repo
>             # Enable to use MySQL 5.7 for CentOS 6
>             [mysql57-community]
>             name=MySQL 5.7 Community Server
>             baseurl=http://repo.mysql.com/yum/mysql-5.7-community/el/6/$basearch/
>             enabled=1
>             gpgcheck=0
>             gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql
>              
>             # Enable to use MySQL 5.7 for CentOS 7
>             [mysql57-community]
>             name=MySQL 5.7 Community Server
>             baseurl=http://repo.mysql.com/yum/mysql-5.7-community/el/7/$basearch/
>             enabled=1
>             gpgcheck=0
>             gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql
        检查一下mysql repo
>         #yum repolist enabled | grep mysql
        安装mysql
>         #yum install mysql-community-server mysql-community-devel mysql-community-client mysql-community-common
        启动mysql
>         #systemctl start mysqld
        察看默认密码
>         #grep "password" /var/log/mysqld.log 
        登陆mysql
>         #mysql -u root -p
        修改密码
>          mysql>set global validate_password_policy=0; //去除密码复杂度限制
>          mysql>set password for root@localhost='12345678';
>          mysql>create database cachecloud charset utf8; 数据库名称和将来配置连接数据库一致
>          mysql>use cachecloud;
>          mysql>source /root/cachecloud/script/cachecloud.sql;
>          mysql>grant all on *.* to 'admin'@'localhost' identified by 'admin123';
>          mysql?quit;
5.安装maven
        安装yum配置工具
>          #yum-config-manager --add-repo http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo
        使用配置工具配置第三方epel源仓库
>          #yum install -y yum-utils
>          #yum-config-manager --add-repo http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo
>          #yum-config-manager --enable epel-apache-maven
        安装maven
>          #yum install -y apache-maven
6。切换JDK为Oracle JDK
        安装官方的Oracle JDK
>          #rpm -ivh jdk-8u181-linux-x64.rpm
        选择java
>          #update-alternatives --config java
        选择Oracle JDK而非openjdk
7。验证
>          #java -version
>          #maven -version
8。本地运行cachecloud
        修改配置文件
>          #vi /root/cachecloud/cachecloud-open-web/src/main/swap/local.properties
>                  cachecloud.db.url = jdbc:mysql://127.0.0.1:3306/cachecloud //数据名称和ip，中文乱码修改成jdbc:mysql://127.0.0.1:3306/cachecloud?useUnicode=true&amp;characterEncoding=UTF-8
>                  cachecloud.db.user = admin  //用户名
>                  cachecloud.db.password = admin123   //密码
>                  cachecloud.maxPoolSize = 20
>                  
>                  isClustered = true
>                  isDebug = true
>                  spring-file = classpath:spring/spring-local.xml
>                  log_base = /opt/cachecloud-web/logs
>                  web.port = 9999 //默认打开端口
>                  log.level = INFO


        在cachecloud根目录下运行
>          #cd /root/cachecloud/
>          #mvn clean compile install -Plocal
>          #cd cachecloud-open-web
>          #mvn spring-boot:run
这是时候就可以输入本机ip：9999登陆，用户名和密码都是admin

10.上线版本编译一下
>          #mvn clean compile install -Ponline
本来还想把文件copy到opt里面去，突然发现有只接可用的脚本在script里面
>          #sh script/deploy.sh /root/  //后面跟的是代码放的路径
>          #sh script/start.sh //启动

11。运行有可能启动一直没有反应，应该是内存不够，我的4G的虚拟机就不够，直接修改start.sh里面的-Xmx4g -Xms4g 改成2g就可以了

12。客户机安装，直接将脚本运行就可以了
>          #yum install wget
>          #./cachecloud-init.sh cachecloud //ssh的帐号，然后会提示输入密码
切记关闭防火墙。

13，修改ssh端口看官方文档吧。


