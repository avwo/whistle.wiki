### 安装根证书RootCA

版本变更点，请查看：[CHANGELOG](https://github.com/avwo/whistle/blob/master/CHANGELOG.md)

1. 下载根证书
2. 安装根证书

	- Windows: [http://program.most.gov.cn/cert/ca.htm](http://program.most.gov.cn/cert/ca.htm)
	- Mac：下载根证书后，双击安装根证书，选择 信任 > 使用此证书时 >总是信任
	- Firefox：菜单 > 首选项 > 高级 > 证书 > 证书机构 > 导入 证书并信任证书


### 启动全局https拦截
![Https](https://raw.githubusercontent.com/avwo/whistleui/master/img/https.png)
### 禁用对部分https请求的拦截

	www.test.com filter://intercept
	/alibaba-inc/ filter://intercept