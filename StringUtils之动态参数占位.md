# StringUtils之动态参数占位

```java
	public static void main(String[] args) {
		String url = "http://www.su.cn?${var01}=100&${var02}=300?dt=${dt001(yyyy-MM-dd)}";
		Map<String,Object> params = new HashMap<String,Object>(){{
			put("var01","startdt");
			put("var02","enddt");
			put("dt001",new Date());
		}};

		System.out.println(StringUtils.evalExp(url,params));
	}
```
输出结果：http://www.su.cn?startdt=100&enddt=300?dt=2018-08-13

${var01} 类似 velocity 占位模式 通过Map进行传值
参数支持日期对象并支持日期对象的格式化模式
比如：
${dt001(yyyy-MM-dd)}
