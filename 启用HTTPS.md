### 安装根证书RootCA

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
	
	
	
### 注意事项

1. 对于需要客户端证书的https请求，whistle无法对这类请求进行拦截，可以设置过滤，对这些请求禁用拦截

		/keyword/ filter://intercept
		#或
		/keyword/ disable://intercept
		
2. 由于新版本Node对一些https的加密算法不再支持，导致一些拦截后的https请求会失败，对这类可以采用类似1的方式过滤掉，或者把本机的Node版本替换成 `0.12.x`

	具体可以参考：[https://github.com/nodejs/node/issues/2244](https://github.com/nodejs/node/issues/2244)
	
3. 如果还有其它问题，可以加群提问：462558941

