已经很多年没有使用过jsp的后台了，目前这个项目的后台就是基于jsp的，所以也研究了下如何将ueditor放在jsp环境下跑起来。其实也还是蛮简单的（我是mac os）。

首先去官网下载jdk，然后在安装下tomcat，我是放在了系统的Java目录下。在bin目录下有启动和关闭server的命令。

从ueditor官网去下载jsp的代码放到tomcat下的webapps目录中。其中有2个文件是跟jsp相关的：

1. jsp目录
2. WEB-INF目录

1. 然后我将jsp/config.json文件中的“imageUrlPrefix”改成了"./"。因为我并不是根目录项目，所以就用了相对路径，其他同理

2. 多图上传中的在线管理也要修改下，在dialogs里的image和background中的js，将urlPrefix写死吧，本来是要配置的，但是一配置就报错了。