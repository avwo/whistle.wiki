### 标准的JSON格式

	{
		“strName”： “str”，
		“boolName”： true，
		“numName”： 0，
		“obj”: {
			"nullName": null
		}
	}
	
### 行形式(通过  `:空格`(冒号+空格)分隔 )

	name1: value1
	name2: value2
	name3: value31 value32 value33
	
### 如果name和value都没有 `空格` 及 `\`、 `/`（如果name或value由特殊字符，可以用encodeURICompnent编码），则可以采用下面这种inline格式

	name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN

	
	
### 如果name和value都没有 `空格` 及 `\`、 `/`（如果name或value由特殊字符，可以用encodeURICompnent编码），则可以采用下面这种inline

	pattern protocol://name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN
	# 或
	protocol://name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN pattern
	
	#如果有特殊字符 `/`、`\` 又不想 `encodeURIComponent`，可以在前面加一个 `&`，或者用 `()`
	pattern protocol://&name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN
	# 或
	protocol://&name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN pattern
	# 也可以用括号括起来(v0.5.2+)
	pattern protocol://(name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN)
	# 或
	protocol://(name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN) pattern