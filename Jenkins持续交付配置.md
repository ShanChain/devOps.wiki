#基于Jenkins的持续交付

通过阿里云容器服务Jenkins实现自动测试和Docker镜像构建，实现高质量的持续集成。示例项目为nodejs工程。


##流程说明：
###建立Jenkins应用
1、每次代码提交到GitHub上的nodejs的项目中，阿里云容器服务Jenkins都会自动触发单元测试，测试通过则继续镜像构建及推送到目标镜像仓库中，最后邮件通知结果。
![devOps流程图](http://img2.tbcdn.cn/L1/461/1/d73063d319a22d6f23f38f9ca06c6838233a9d7a)
2、可以直接使用阿里云容器服务提供的jenkins示例模版创建Jenkins应用和slave节点。
![创建Jenkins应用](http://img2.tbcdn.cn/L1/461/1/5dceae2e0300796192f6b1ab4b19e7a5c5d18acf)
3、创建成功后，Jenkins应用和slave节点就出现在服务列表中。 
![创建成功](http://img3.tbcdn.cn/L1/461/1/a2cdba33c11b6fd303f20ece73a16fc31bfe8efe)
4、打开容器服务提供的访问端点，就可以使用刚刚部署的Jenkins应用。 
![访问Jenkins应用](http://img2.tbcdn.cn/L1/461/1/53e76a4cceb41d5c6164d1f7c54f6d6adaea8782)
###自动化测试
1、将slave容器配置成Jenkins应用的slave节点。 打开Jenkins应用，进入系统设置界面，选择管理节点，新建节点，配置相应参数。如下图所示。
![创建slave节点](http://img4.tbcdn.cn/L1/461/1/4217b3e760ed06b2e9f20fe21064b236eda40bc7)
tips:

－－标签为slave的唯一标识。

－－slave容器和Jenkins容器同时运行在阿里云平台上，因此填写外网访问不到的容器节点IP，隔离测试环境。
![关联slave容器](http://img1.tbcdn.cn/L1/461/1/8784058eb41832a2ee315212efe71f70bf2d6945)
－－添加Credential的时候，使用创建slave-nodejs镜像的Dockerfile里的jenkins用户（初始密码是jenkins）。镜像Dockerfile地址：https://github.com/AliyunContainerService/jenkins-slaves/tree/master/jenkins-slave-dind-nodejs。

2、创建项目实现自动化测试。

－－新建Item,选择构建一个自由风格的软件项目。填写项目名称，并选择项目运行节点，此示例填写上述准备的slave-nodejs-ut节点。
![创建测试实例](https://github.com/ShanChain/devOps/raw/master/pic/ca819517f4c1c5501d8962768848580bdb575025.png)
－－配置源码管理和代码分支，此示例中源代码使用GitHub管理。
![源码管理](https://github.com/ShanChain/devOps/raw/master/pic/d06024699b17ea4e8ef6a6aa40891a575546737b.png)
－－配置构建触发器，此示例采用结合GitHub Webhooks & services实现自动触发项目执行。
![构建触发器](https://github.com/ShanChain/devOps/raw/master/pic/4e7f448f7cfe58f503446faa5bee08d7074d1637.png)
－－在GitHub中添加Jenkins的service hook，完成自动触发实现。
在GitHub 项目主页点击settings tab,左侧菜单栏选择Webhooks & services, Add Service，下拉框中选择Jenkins(Git plugin)。在Jenkins hook url对话框中填写${Jenkins IP}/github-webhook/，例如：

```
http://jenkins.cd****************.cn-beijing.alicontainer.com/github-webhook/
```

－－增加Execute shell类型的构建步骤，编写shell脚本执行测试。
![测试脚本](https://github.com/ShanChain/devOps/raw/master/pic/c405b9521cd9b9eaf082c6c6cb37382eb6387a03.png)
tips：
在package.josn中添加

```
  "scripts": {
    "test": "mocha"
  },
```
在运行npm test时会掉用mocha进行测试
###创建项目实现自动构建，推送镜像。
1、新建Item,选择构建一个自由风格的软件项目。填写项目名称，并选择项目运行节点，此示例填写上述准备的slave-nodejs-ut节点。

2、配置源码管理和代码分支，此示例中源代码使用GitHub管理。

3、添加如下触发器，设置只有在单元测试成功之后才执行自动构建镜像。
 
![设置测试触发器](https://github.com/ShanChain/devOps/raw/master/pic/85a0c731f28d83b7c30e45b790ccd863cdff1ccd.png)
4、编写构建镜像和推送镜像的shell脚本。
![构建镜像并更新](https://github.com/ShanChain/devOps/raw/master/pic/b61e8f5fb2f91f85fc2d537e1e7fe58f923f7147.png)
本示例的Command如下：

```
sudo docker build -t registry.cn-hangzhou.aliyuncs.com/xxxxxxxx/jenkins-test .
sudo docker login -u {$userName} -p {$password} registry.cn-hangzhou.aliyuncs.com
sudo docker push registry.cn-hangzhou.aliyuncs.com/xxxxxxxx/jenkins-test
```
tips:用户可能需申请阿里云开发者资格使用阿里云的镜像仓库。userName为阿里云账户名，password为docker仓库登陆密码。
###自动重新部署
1、创建容器应用，例如创建nodejs-demo应用
首次创建使用编排模板，创建nodejs-demo应用。
```
express:
  image: 'registry.aliyuncs.com/qinyujia-test/nodejs-demo'
  expose:
      - '22'
      - '3000'
  restart: always
  labels:
      aliyun.routing.port_3000: express
```
2、选择刚刚创建的应用nodejs-demo, 创建触发器。
![创建触发器](http://img4.tbcdn.cn/L1/461/1/effc2c6b57b30c63972d55e15a3473ad9ff831ea) 
3、在创建项目实现自动构建，推送镜像的shell脚本中添加一行,地址即为上文创建的触发器给出的触发器链接。

```
curl ‘https://cs.console.aliyun.com/hook/trigger?triggerUrl=***==&secret=***’
```
tips:
把创建项目实现自动构建，推送镜像的示例的Command改为：

```
sudo docker build -t registry.cn-hangzhou.aliyuncs.com/xxxxxxxx/jenkins-test .
sudo docker login -u {$userName} -p {$password} registry.cn-hangzhou.aliyuncs.com
sudo docker push registry.cn-hangzhou.aliyuncs.com/xxxxxxxx/jenkins-test
curl ‘https://cs.console.aliyun.com/hook/trigger?triggerUrl=***==&secret=***’
```




