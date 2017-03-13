**代码规范 之 浅见**

**1、项目说明文档一般命名为Readme.md**

a) 项目名称
b) 项目描述
c) 项目安装、配置及技术说明
d）如有必要可以做个项目文件说明
	示例如下：
![Alt text](./1489375203236.png)

**2、文件目录**

所选框架的不同，目录文件是不同的，如需添加自定义的目录文件需依据MVC模式。
1、建议目录层级不要多余三级，嵌套太深不利于项目的阅读。
2.、module、middlewares、public、client、util、sever。。。等主流目录文件基本满足需求
3、命名 
小写，简明，统一，如在项目中有 ‘作品’ 这个模块，文件中所有关于它的文件命名要统一翻译，works or product
4、功能
同一个目录文件下的文件，要具有该目录文件名含义相匹配的功能或者是分类。如 middlewares 文件夹下的文件都是中间件

**3、注释**
	1、文件头注明文件文件创建者
	2、文件内的函数或方法注明功能，如需特别注明可以标注所传参数的特性
		如：
	>		
//根据state值获取相应数据，state 类型 Integer enum :[1,2,3,4,5]
		exports.getDataByState = function(state){
			var data = [];
			// TODO
			....
			return data;
		}
 
 
   3、方法内复杂逻辑或条件判断
	
		
**4、[Restful API](http://www.ruanyifeng.com/blog/2014/05/restful_api.html) **
		简单来说是一种API定义规范。
1、将数据库中的资源与服务器中API统一命名。
如：数据库中有个collection 命名为users。
		增删改查API示例如下：
	>	
POST: /users
DELETE: /users/:userId
PUT: /users
GET: /users

2、API访问返回status值

| status      |     response |   method   |
| :-------- | --------:| :------: |
| 200    |   success |  GET  |
| 201    |   success |  POST DELETE PUT  |
| 400    |   参数错误 |
| 404    |   无数据 |
| 401    |   验证失败|
| 403    |   禁止访问|
| 500    |   服务器错误|

3、返回数据 JSON格式
示例如下：
> response.status(200).json({ "data": [{ "name": "Tom" }, { "name": "Jack" }],
> "count": 2 }) //数组
> 
> response.status(200).json({ "data": { "name": "July" } })
> 
> response.status(201).json({ "message": "success" })

