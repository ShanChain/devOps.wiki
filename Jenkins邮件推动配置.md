#Jenkins配置邮件推送结果
如果希望单元测试或者镜像构建的结果能够通过邮件推送给相关开发人员或者项目执行发起者。可以通过如下配置来实现。
##Jenkins应用系统参数设置
1、在Jenkins主页，选择系统管理，系统设置，配置Jenkins系统管理员邮箱。
2、配置SMTP server等相关信息，并设置默认邮件接收人列表。如下图所示。
![邮件配置](https://github.com/ShanChain/devOps/raw/master/pic/e56d2c4b5398caa454a7c396fc033b056e0ebba2.png)
tips:
如果使用阿里云企业邮箱，SMTP server设置为
```
smtp.mxhichina.com
```
##Jenkins项目邮件推送配置
1、在Jenkins项目中添加构建后操作步骤，选择Editable Email Notification类型，填写邮件接收人列表。
![邮件配置](https://github.com/ShanChain/devOps/raw/master/pic/d1c1c193198099ab4c4dcd8e5b3e08fb0d923d1f.png)