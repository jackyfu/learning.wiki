# Install
###### 1. Get Nodejs and install [download Nodejs](http://nodejs.org) (关于安装目录：比如E://env/nodejs)  

    1).使用npm 管理Nodejs的包，npm（node package manager）nodejs的包管理器，用于node插件管理（包括安装、卸载、管理依赖等）;
    2).常用参数：
        -g: 全局安装   -- 将会安装在C:\Users\Administrator\AppData\Roaming\npm，并且写入系统环境变量；  
            非全局安装 -- 将会安装在当前定位目录；
            全局安装可以通过命令行在任何地方调用它，本地安装将安装在定位目录的node_modules文件夹下，通过require()调用；
        --save:将保存配置信息至package.json(package.json 是nodejs项目配置文件)
        -dev:保存至package.json的devDependencies节点，不指定-dev将保存至dependencies节点
    3).为什么要保存至package.json？因为node插件包相对来说非常庞大，所以不加入版本管理，将配置信息写入package.json并将其加入版本管理，其他开发者对应下载即可（命令提示符执行npm install，则会根据package.json下载所有需要的包，npm install --production只下载dependencies节点的包）
    4).npm卸载插件：npm uninstall <name> [-g] [--save-dev]  **PS：不要直接删除本地插件包**
    5).npm更新插件：npm update <name> [-g] [--save-dev]  （更新全部插件：npm update [--save-dev]）
    6).当前目录已安装插件：npm list
    7). 安装国内镜像：npm install cnpm -g --registry=https://registry.npm.taobao.org （cnpm跟npm用法完全一致，只是在执行命令时将npm改为cnpm）

###### 2. 安装全局 gulp: cnpm install gulp -g 

###### 3. 初始化配置：cnpm init 或者手动创建package.json 建议自动创建，这样效率高。

###### 4. 本地安装gulp插件: cnpm install --save-dev   cnpm install gulp-less --save-dev
