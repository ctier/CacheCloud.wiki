Docker 有三个主要的作用：Build, Ship和Run。使用docker compose我们可以在Run的层面解决很多实际问题，如：通过创建compose(基于YUML语法)文件，在这个文件上面描述应用的架构，如使用什么镜像、数据卷、网络、绑定服务端口等等，然后再用一条命令就可以管理所有的服务（如启动、停止、重启、日志监控等等）。 

安装
>     curl -L https://github.com/docker/compose/releases/download/1.23.0-rc2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
>     chmod +x /usr/local/bin/docker-compose
>     docker-compose version

然后开始配置使用,这里是在/root目录下新建的
>     mkdir compose
>     cd compose
>     touch docker-compose.yml  //我居然第一次用这个命令
>     vi docker-compose.yml
编辑配置文件
>     
>     
>     
启动
>     docker-compose up -d 
查看运行状况
>     docker-compose ps

