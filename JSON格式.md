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
	
### 如果name和value都没有 `\` 及 `/`、`空格`，或者没有 `空格` 但包含 `|` 或 `&`，则可以采用下面这种inline写法

	pattern protocol://name1:values|name2:value2|name3|name4:|name5:value5|nameN:valueN
	# 或
	protocol://name1:values|name2:value2|name3|name4:|name5:value5|nameN:valueN pattern
	
	
	pattern protocol://name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN
	# 或
	protocol://name1=values&name2=value2&name3&name4=&name5=value5&nameN=valueN pattern