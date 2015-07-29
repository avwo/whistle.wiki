# 启用https

启动whistle后，首先通过下载根证书[RootCA](http://local.whistlejs.com/rootca.html)(或者点击配置页面右上角的more菜单下面的RootCA入口)，按提示安装完根证书后，设置过滤来拦截https请求;可以通过三种匹配方式：域名、正则来指定过滤哪些https请求需要:

	#拦截所有https请求
	/./ filter://https

	#拦截谷歌的https请求
	/google/ filter://https

	#拦截百度的https请求
	www.baidu.com filter://https

filter的更多功能可以查看[匹配方式](匹配方式)，[基本功能](基本功能)