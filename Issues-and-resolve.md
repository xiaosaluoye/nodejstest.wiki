1.安装mysql
提示Error: tunneling socket could not be established, cause=connect ECONNREFUSED 10.232.207.137:8080
解决办法:
>npm config set proxy null
>npm config set https-proxy null
2.mysql的安装路径
npm install mysql -g 这样就会安装在nodejs目录下