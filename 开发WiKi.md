Welcome to the campus_sec_deal wiki!
------------------------
## 项目

- 项目名： `校园二手交易平台`

- 项目英文名：`campus_sec_deal`

- 包名：`edu.njust.campus_sec_deal`
- 版本：`V1.3`

- 前后端交互模式：`前后端分离`

**注意**：该项目是前后端分离项目，因此前后端开发可以采用并行开发模式进行，后端使用`postman`或`apifox`工具进行`API`测试，前端可通过`mock`工具进行测试。

## 目录

```yaml
功能

详细说明
	- 注册
	- 登录、注销、找回密码
	- 修改个人信息
	- 发布商品
	- 发布征品
	- 编辑商品
	- 编辑征品
	- 交易私聊
	- 下单
	- 支付订单
	- 取消订单
	- 完成订单
	- 订单超时取消
	- 订单提醒
	- 物品搜索
	- 账户钱包

页面路由
	- 主页
	- 个人信息页
	- 用户信息页
	- 发布信息
	- 发布管理
	- 订单管理
	- 钱包账户
	- 注册页面
	- 登录页面
	- 找回密码
	- 交易私聊
	- 用户下单

数据库部分
	- 数据库
	- 数据表
		- campus_user表
		- campus_publish表
		- campus_order表
		- campus_wallet表
		- campus_sec_deal.sql文件
		- campus_demo_data.sql文件

RESTful API
	- 使用原则
	- 返回状态码
	- 验证码
	- 图片上传
	- 注册
	- 找回密码
	- 获取用户简介
	- 登录
	- 修改个人信息
		- 修改头像
		- 修改电话
		- 修改邮箱
		- 修改签名
		- 修改登录密码
		- 修改支付密码
		
	- 验证用户信息
		- 电话号验证
		- 邮箱号验证
		- 用户ID验证
		- 发布订单验证
		- 用户余额验证
		
	- 发布管理
		- 发布信息
		- 获取物品信息
		- 编辑发布
			- 修改发布
			- 删除发布
			
	- 订单管理
		- 订单生成
		- 获取订单信息
		- 支付订单
		- 取消订单
		- 完成订单
	
	- 钱包账户
		- 余额查询
		- 余额提现
		
	- 交易私聊
	- 订单提醒
	- 物品搜索
	- 订单搜索
```





## 功能

| 序号 |         功能         |                             描述                             |
| :--: | :------------------: | :----------------------------------------------------------: |
|  1   |         注册         |                      用户可注册平台账户                      |
|  2   | 登录、注销、找回密码 | 未登录状态下不能操作功能、登陆后可手动注销登录状态、忘记密码可以找回密码 |
|  3   |     修改个人信息     |                      用户可修改个人信息                      |
|  4   |       发布商品       |                      用户可发布二手商品                      |
|  5   |       发布征品       |                      用户可发布二手征品                      |
|  6   |       编辑商品       |              用户可修改发布的商品信息或删除商品              |
|  7   |       编辑征品       |              用户可修改发布的征品信息或删除征品              |
|  8   |       交易私聊       |                  买卖双方可在交易前进行私聊                  |
|  9   |         下单         |                     用户下单自动生成订单                     |
|  10  |       支付订单       |                  订单待付款时用户可支付订单                  |
|  11  |       取消订单       |                       下单者可取消订单                       |
|  12  |       完成订单       |                     交易完成可以完成订单                     |
|  13  |     订单超时取消     |            待支付的订单或待交易的订单超时自动取消            |
|  14  |       订单提醒       |                   当有新订单时会提醒发布者                   |
|  15  |       物品搜索       |                  二手商城可以搜索商品或征品                  |
|  16  |       订单搜索       |                用户后台可以搜索与之相关的订单                |
|  17  |       账户钱包       |                      提现和充值账户余额                      |

## 详细说明

**1.注册**

```yaml
- 用户第一次使用平台时，可以点击注册按钮进行注册。
- 用户注册时，需要填写如下信息：
	- 用户名（字符串，长度在4-8个字符，可由数字、大小写字母、下划线组成，不同用户的用户名可重复）。
	- 手机号（字符串，长度在11个字符，要求为大陆电话号码）。
	- 邮箱（字符串，长度在6-20个字符，要求符合邮箱规则）。
	- 登录密码（密码由数字、大小写字母、英文状态下的.或@构成，长度在8-12个字符）。
- 用户输入的信息要有合法性，比如电话和邮箱要有效，密码长度和组成要符合规则限制。
- 用户注册时需要输2遍密码，且要求两次密码一致。
- 用户注册时需要填写验证码，验证码由前端调用后端API获得，长度为4个字符的字符串，前端需要将其生成为图片，以避免被暴库。
- 用户最终点击提交按钮的时候，前端需要检验信息的合法性，比如上述的规则合法性及验证码正确，才给予提交到后端，勿提交无效信息。
- 后端会根据前端提交的注册信息并生成唯一UID和注册时间一并写入数据库。
```

注：前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。



**2.登录**

```yaml
- 用户在未登录状态下只能浏览平台主页，不能操作平台的用户功能。

- 用户在登录时，需要填写如下信息：
	- 电话号或邮箱或UID：作为区分其他用户的凭证，必填。前端需校验填写信息是否合法。
	- 登陆密码：这个没啥好说的，必填。
	- 验证码：必填。
- 验证码由前端调用后端API获得，长度为4个字符的字符串，前端需要将其生成为图片，以避免被暴库。
- 前端在提交用户登录信息时应检验信息的合法性，不要给后端提交无效信息。
- 若后端未查询到该用户信息，则前端给予[该用户不存在！]的提示。

- 用户忘记密码时，可以点击登录页面的[找回密码]进行找回密码，需要填写如下信息：
	- 电话号和邮箱和UID：三者需要填写完整，必填。前端需校验填写信息是否合法。
	- 验证码：必填。填写正确的验证码且合法以后，前端请求后端校验是否有该用户的信息，若有则跳转到重置密码<模态框>。
	- 新的密码：必填。用户此时可在模态框里填写新的登录密码，密码需要符合规则，且需要输入2遍。
- 用户填写完新的密码后，前端应校验两次密码是否一致，密码是否符合法，若满足条件则调用API提交给后端。
- 用户成功重置密码以后，前端自动跳转到登录页。

- 用户登录以后，主页的[登录]按钮变成[注销]。用户点击注销则会退出登录状态，前端恢复到未登录状态。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 前后端的用户登录控制用的是`token`校验，建议自己了解一下`Vue.js`和`SpringBoot`之间token的机制。
- **用户在未登录状态下就算直接访问对应功能页的`URL`，前端需要给予过滤和屏蔽，并跳转到登录页面。**



**3.修改个人信息**

```yaml
- 用户可以在主页，即`http://www.xxx.com/user/{uid}`下看到自己的个人信息，个人信息包括：
	- UID：用户的id。
	- 用户头像：默认(default)为一张灰色头像。
	- 电话：去敏，如 182****8524。
	- 邮箱：去敏，如 ra**ns@foxmail.com
	- 个人签名：默认为{这人很懒，什么都没写}，长度在6-20个字符。
	- [重置登录密码]和[重置支付密码]俩按钮，其中：
		- [重置登陆密码]的操作和上述改密码弹出模态框以后的操作一致。
		- [重置支付密码]不需要输入旧密码，默认(default)为{123456}，密码为6为无符号整型数字。
		- 重置登陆密码调用的接口和上述改密码的接口一致；
		- 重置支付密码调用的接口是单独的接口，但是提交的数据格式一致。

- 用户可修改的信息有：
	- 修改头像：用户可上传新的照片，照片不得大于1MB，且文件为png或jpg格式。前端需要对头像进行压缩后上传到后端，后端返回图片URL。
	- 修改电话：电话需要合法。
	- 修改邮箱：邮箱要合法。
	- 修改签名：签名要合法。
	- 修改密码：见上述的[重置登录密码]和[重置支付密码]部分。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户修改信息是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。
- 用户修改上述的任何一项均需要前端调用一次对应的接口。



**4.发布商品**

```yaml
- 用户可以在自己的主页，即`http://www.xxx.com/user/{uid}`里发布商品，发布时需要填写如下信息：
	- 商品名：字符串，长度为4-10个字符，必填。
	- 商品描述：字符串，长度为8-20个字符，必填。
	- 商品分类：无符号整数，长度为2，代表不同类别，比如数码产品、书籍等，必选。
	- 商品原价：单精度浮点数，保留到小数点后2位，必填。
	- 商品现价：单精度浮点数，保留到小数点后2位，必填。
	- 新旧程度：无符号整数，长度为2，范围为[01-10]，分别对应1-10成新，必选。
	- 商品图片：用户可上传商品照片，照片不得大于1MB，且文件为png或jpg格式。前端需要对图片进行压缩后上传到后端，后端返回图片URL。
	- 联系电话：卖家的联系电话，长度为11的字符串，数据要合法。
	
-前端在上传商品信息数据的时候，需要先校验数据的合法性，不要给后端提交无效信息。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户修改信息是要在登录状态下才可以进行修改，因此前后端均需要校验`token`的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。
- 用户点击`[下单]`按钮时，前端先校验、压缩和上传图片，回调后端返回的图片`URL`。
- 然后前端将图片URL连同表单整体转换成`json`数据进行一次性提交。



**5.发布征品**

```yaml
- 用户可以在自己的主页，即`http://www.xxx.com/user/{uid}`里发布征品，发布时需要填写如下信息：
	- 征品名：字符串，长度为4-10个字符，必填。
	- 征品描述：字符串，长度为8-20个字符，必填。
	- 征品分类：无符号整数，长度为2，代表不同类别，比如数码产品、书籍等，必选。
	- 征品原价：单精度浮点数，保留到小数点后2位，必填。
	- 征品现价：单精度浮点数，保留到小数点后2位，必填。
	- 新旧程度：无符号整数，长度为2，范围为[01-10]，分别对应1-10成新，必选。
	- 征品图片：用户可上传征品照片，照片不得大于1MB，且文件为png或jpg格式。前端需要对图片进行压缩后上传到后端，后端返回图片URL。
	- 联系电话：买家的联系电话，长度为11的字符串，数据要合法。
	
- 前端在上传征品信息数据的时候，需要先校验数据的合法性，不要给后端提交无效信息。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户修改信息是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。
- 用户点击`[下单]`按钮时，前端先校验、压缩和上传图片，回调后端返回的图片URL。
- 然后前端将图片URL连同表单整体转换成json数据进行一次性提交。



**6.编辑商品**

```yaml
- 商品发布者可以编辑自己发布的商品信息，包括以下两个功能：
	- 修改商品信息：修改方式和发布方式一样，具体见[发布商品]部分的详细说明。
	- 删除商品：卖家可删除自己发布的商品信息。

- 注意：编辑商品的操作在已经生成订单后无效，仅能在未生成订单时可进行编辑操作！
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户修改信息是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。
- 用户更新信息时需整体转换成json数据进行一次性提交。



**7.编辑征品**

```yaml
- 征品发布者可以编辑自己发布的征品信息，包括以下两个功能：
	- 修改征品信息：修改方式和发布方式一样，具体见[发布征品]部分的详细说明。
	- 删除征品：买家可删除自己发布的征品信息。

- 注意：编辑征品的操作在已经生成订单后无效，仅能在未生成订单时可进行编辑操作！
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户修改信息是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。
- 用户更新信息时需整体转换成json数据进行一次性提交。



**8.交易私聊**

```yaml
- 用户在商品/征品页，可以在交易前与信息发布者进行私聊，以达成双方一致的交易意见。
- 用户私聊界面类似QQ聊天界面，将显示用户的昵称、头像、消息内容和消息时间。
- 本部分采用WebSoket技术实现。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户修改信息是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。



**9.订单生成**

```yaml
- 用户在商品/征品页可下单，下单时需要填写如下信息：
	- 交易地点：字符串，长度为10-20个字符，必填。
	- 联系电话：字符串，长度为11个字符，须校验其合法性。
	
- 买家填好信息并下单时，需要支付订单；此时前端会调用用户钱包数据表查询余额，若余额不足以支付，则生成的订单状态为待付款，若完成支付则订单状态为待交易。若为征品，卖家无须支付订单即可下单。
- 具体是什么状态是前端提交完订单信息以后，后端会返回前端该订单的状态，因此前端需要回调订单状态信息。
- 前端提交给后端的订单信息有：
	- 物品ID
	- 下单者ID
	- 下单者电话
	- 交易地点

- 后端会自动生成订单信息并写入数据库。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户提交订单是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。

**10.订单状态**

```yaml
- 订单一共有如下4个状态（包含对应的代码）：
	- 待付款：3（仅对商品订单有效）
	- 待交易：2
	- 已取消：1
	- 已完成：0
订单状态为无符号整数，长度为1。

- 在用户的订单详情页，即'http://www.xxx.com/user/{uid}/order'页可看到订单信息，其中{待付款}和{待交易}状态可以取消订单，取消时自动退款到买家账户上，退款成功后订单显示为灰色的{已取消}状态。{已完成}和{已取消}状态不可取消订单。
- 付款订单：该功能仅针对商品订单有效，即买家下单时若未支付，则该订单为{待支付}状态，买家可支付该订单，支付后为{待交易}状态，因此付款订单时，前端需要给后端提交：
	- 订单ID，后端根据订单ID完成扣款和改变订单状态的逻辑，并返回状态给前端，因此前端需要回调订单状态。
	
- 取消订单：若是征品信息，则卖家可取消订单，买家不可取消订单，若卖家取消订单，则钱会退还给买家。若是商品，买家可取消订单，卖家不可取消订单，若买家取消订单，则钱会退还给买家。
- 已取消：下单方取消订单后，前端回调后端返回数据，将订单状态改变为{已取消}。
- 已完成：付款方点击[完成交易]按钮，则该订单完成。

- {待付款}{待交易}{已完成}三个状态时，前端看不到该订单中商品的信息，而{已取消}订单状态对应的商品信息会恢复到前台显示，因此前端完成相关的修改逻辑后需要刷新页面。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户提交订单是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。
- 该部分前端需要回调订单状态！



11.**账户钱包**

```yaml
- 用户可看到钱包余额，且可进行提现和充值操作。
- 用户余额：浮点型数，保留小数点后2位。
```

注：

- 前端在校验数据合法性的时候可以使用正则表达式。前端提交的信息字段具体见`API`说明部分。
- 用户提交订单是要在登录状态下才可以进行修改，因此前后端均需要校验token的有效性，若没有token或者token过期均不能进入该页面，也不能调用相关的`API`。



12.**订单提醒**

当有用户下单物品时（含征品商品），系统会自动给发布者推送下单通知。



## 页面路由

上面的功能对应不同的路由，下面进行详细介绍：

### 主页

主页的URL为：`http://domain:port/`。

其中主页在能看到：

- 商品信息
- 征品信息
- 用户状态栏，其中若用户未登录时，则显示的是`[登录]`和`[注册]`按钮；用户登陆后，显示的是`[退出]`和`[个人]`按钮。



### 个人信息页

个人信息页的URL为：`http://domain:port/user/{uid}/`。

用户信息页可以修改个人信息，中间栏是个人信息，其下方是`[重置登陆密码]`和`[重置支付密码]`按钮。

左侧是选项卡片栏，有`[发布信息][发布管理][订单管理][钱包账户]`四个选项卡，点击相应的卡片会跳转不同的URL路由页面。



### 用户信息页

用户信息页的URL为：`http://domain:port/user/{uid}/`。

用户信息不同于个人信息，前者是在首页即商城页点击用户头像便可看到个人介绍。

### 发布信息

信息发布页的URL为：`http://domain:port/user/{uid}/publish/`。

发布页有`[发布征品][发布商品]`俩按钮，点击不同按钮对应填写不同发布信息。



### 发布管理

发布管理页的URL为：`http://domain:port/user/{uid}/publish-manage/`。

该页面可看到和修改商品/征品信息，具体限制见上述的详细说明部分。



### 订单管理

订单管理的URL为：`http://domain:port/user/{uid}/order-manage/`。

该页面可以看到订单信息和管理订单状态。



### 钱包账户

钱包账户的URL为：`http://domain:port/user/{uid}/wallet/`。

该页面能看到用户余额，`[充值]`和`[提现]`按钮。充值和提现时弹出来的是模态窗口，需要输入支付密码才能提交修改信息。



### 注册页面

注册页面的URL为：`http://domain:port/register/`。



### 登录页面

登录页面的URL为：`http://domain:port/login/`。



### 找回密码

找回密码页面的URL为：`http://domain:port/reset-pwd/`。



### 交易私聊页

交易私聊页的URL为：`http://domain:port/chat/{cid}/`。

具体设计待完善。



### 用户下单

用户下单时请在主页弹出下单`[模态窗口]`，让用户输入相关信息进行下单，下单后弹出支付`[模态窗口]`，支付完成后自动跳转到`[订单管理]`页。

或：`http://domain:port/buy`



## 数据库部分

### 数据库

数据库文件名为：`campus_sec_deal`

数据库：`MySQL`

数据库引擎：`InnoDB`

数据库编码：`utf8mb4`



### 数据表

数据表一共有如下5张表：

```yaml
- campus_user		#用户信息表
- campus_publish	#发布信息表
- campus_chat		#交易私聊表
- campus_order		#订单信息表
- campus_wallet		#账户钱包表
- campus_notice		#订单通知表
```



#### campus_user表

|  字段名   |   字段类型   |         描述         |            缺省值             |        备注        |
| :-------: | :----------: | :------------------: | :---------------------------: | :----------------: |
|  user_id  |   CHAR(14)   |  用户信息唯一标识符  |           NOT NULL            | 主键，由时间戳确定 |
| user_name | VARCHAR(20)  |        用户名        |           NOT NULL            |                    |
| user_time |     DATE     |     用户注册日期     |         `0000-00-00`          |                    |
| user_tel  |   CHAR(11)   |     用户电话号码     |           NOT NULL            |       候选健       |
| user_mail | VARCHAR(20)  |      用户邮箱号      |           NOT NULL            |       候选键       |
| user_sign | VARCHAR(100) |     用户个性签名     |   `这个人很懒，什么都没写`    |                    |
|  img_url  | VARCHAR(100) | 用户头像本地相对路径 | ``/imgs/0/{uuid}.{img_type}`` |     0:用户头像     |
| user_pwd  | VARCHAR(12)  |     用户登录密码     |           NOT NULL            |                    |



#### campus_publish表

|      字段名      |   字段类型   |         描述         |            缺省值             |          备注          |
| :--------------: | :----------: | :------------------: | :---------------------------: | :--------------------: |
|    publish_id    |   CHAR(14)   |  发布信息唯一标识符  |       `00000000000000`        |   主键，由时间戳确定   |
|   publisher_id   |   CHAR(14)   | 发布者信息唯一标识符 |           NOT NULL            |   外键，关联user_id    |
|   publish_time   |  TIMESTAMP   |    信息发布时间戳    |     `0000-00-00 00:00:00`     |                        |
|   publish_type   |    INT(1)    |     发布信息类别     |           NOT NULL            |     0:商品 1:征品      |
|  publish_status  |   BOOLEAN    |     信息是否显示     |            `true`             | false:不显示 true:显示 |
|   publish_name   | VARCHAR(20)  |       物品名称       |             NULL              |                        |
| publish_describe | VARCHAR(500) |       物品描述       |        `暂无描述信息`         |                        |
|   publish_cat    |    INT(1)    |       物品分类       |           NOT NULL            |    0-9对应不同类别     |
|  publish_Oprice  |    FLOAT     |       物品原价       |           NOT NULL            |                        |
|  publish_Nprice  |    FLOAT     |       物品现价       |           NOT NULL            |                        |
|  publish_degree  |    INT(2)    |     物品新旧程度     |              `9`              |  1-10对应不同新旧程度  |
|     img_url      | VARCHAR(100) | 物品图片本地相对路径 | ``/imgs/1/{uuid}.{img_type}`` |     1:商品 2:征品      |
|  publisher_tel   |   CHAR(11)   |    发布者联系电话    |           NOT NULL            |                        |



#### campus_chat表

|    字段名    |   字段类型   |      描述      |  缺省值  |        备注        |
| :----------: | :----------: | :------------: | :------: | :----------------: |
|   chat_id    |   CHAR(14)   |   聊天房间号   | NOT NULL | 主键，由时间戳确定 |
|    msg_id    |     INT      |     消息ID     |   `0`    |        递增        |
|   from_id    |   CHAR(14)   |   发消息者ID   | NOT NULL | 外键，关联user_id  |
| chat_content | VARCHAR(500) |    消息内容    |   NULL   |                    |
|  send_time   |  TIMESTAMP   | 消息发送时间戳 | NOT NULL |                    |
|    to_id     |   CHAR(14)   |   收消息者ID   | NOT NULL | 外键，关联user_id  |



#### campus_order表

|    字段名    |   字段类型   |         描述         |        缺省值         |                备注                 |
| :----------: | :----------: | :------------------: | :-------------------: | :---------------------------------: |
|   order_id   |   CHAR(32)   |    订单唯一标识符    |       NOT NULL        |            主键，UUID值             |
|  order_time  |  TIMESTAMP   |    订单生成时间戳    | `0000-00-00 00:00:00` |                                     |
|   goods_id   |   CHAR(14)   |    物品唯一标识符    |       NOT NULL        |        外键，关联publish_id         |
| receiver_id  | VARCHAR(20)  | 下单者信息唯一标识符 |       NOT NULL        |          外键，关联user_id          |
| receiver_tel |   CHAR(11)   |    下单者联系电话    |       NOT NULL        |                                     |
|  deal_addr   | VARCHAR(200) |       交易地点       |       NOT NULL        |                                     |
| order_status |    INT(1)    |       订单状态       |          `3`          | 3:待付款 2:待交易 1:已取消 0:已完成 |



#### campus_wallet表

|     字段名     | 字段类型 |        描述        |  缺省值  |        备注         |
| :------------: | :------: | :----------------: | :------: | :-----------------: |
|   wallet_id    | CHAR(14) | 用户钱包唯一标识符 | NOT NULL | 主键，由user_id触发 |
|    user_id     | CHAR(14) | 用户信息唯一标识符 | NOT NULL |        外键         |
| wallet_balance |  FLOAT   | 用户的钱包账户余额 |  `0.00`  |                     |
|   wallet_pwd   |  INT(6)  |  用户钱包支付密码  | `888888` |                     |



#### campus_notice表

|    字段名    | 字段类型  |         描述         |  缺省值  |         备注          |
| :----------: | :-------: | :------------------: | :------: | :-------------------: |
|   order_id   | CHAR(32)  |    订单唯一标识符    | NOT NULL | 主键，关联order表主键 |
|   opt_time   | TIMESTAMP |      操作时间戳      | NOT NULL |                       |
| publisher_id | CHAR(14)  | 发布者信息唯一标识符 | NOT NULL |   外键，关联user_id   |
| receiver_id  | CHAR(14)  | 下单者信息唯一标识符 | NOT NULL |   外键，关联user_id   |
| order_status |    INT    |       订单状态       | NOT NULL |                       |



#### campus_sec_deal.sql文件

```sql
# 校园二手交易平台------campus_sec_deal--------------------------------------------
# 作者: Colyn         日期: 2022-09-12
# 数据库: MySQL       编码: utf8mb4      引擎: InnoDB      排序: utf8mb4_0900_ai_ci
# ------------------------------------------------------------------------------
# _________
# \_   ___ \______    _____ ______  __  __   ______
#  /    \  \/\__  \  /     \ \___ \ |  ||  \/  ___/
#  \     \____/ __ \|  Y Y  \  |_\ \|  |_|  /\___ \
#   \______  (____  /__|_|  /|   __/|_____//____/ /
#          \/     \/      \/ |__|               \/
# -----------------------------------------------------------------------------

# 创建数据库
DROP DATABASE IF EXISTS campus_sec_deal;
CREATE DATABASE campus_sec_deal DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
show databases;

# 创建数据表
USE campus_sec_deal;

# 创建campus_user表
DROP TABLE IF EXISTS `campus_user`;
CREATE TABLE `campus_user`
(
    `user_id`   CHAR(14)     NOT NULL DEFAULT (CURRENT_TIMESTAMP + 0) COMMENT '用户信息唯一标识符',
    `user_name` VARCHAR(30)  NOT NULL COMMENT '用户名',
    `user_time` DATE         NOT NULL DEFAULT (CURRENT_DATE) COMMENT '用户信息唯一标识符',
    `user_tel`  CHAR(11)     NOT NULL COMMENT '用户电话号码',
    `user_mail` VARCHAR(20)  NOT NULL COMMENT '用户邮箱号',
    `user_sign` VARCHAR(100) NULL     DEFAULT ('这个人很懒，什么都没写') COMMENT '用户个性签名',
    `img_url`   VARCHAR(100) NULL     DEFAULT ('/imgs/0/default.jpg') COMMENT '用户头像本地相对路径',
    `user_pwd`  VARCHAR(12)  NOT NULL COMMENT '用户登录密码',
    UNIQUE KEY (`user_tel`),
    UNIQUE KEY (`user_mail`),
    PRIMARY KEY (`user_id`)
) COMMENT = '用户信息表', DEFAULT CHARSET = utf8;

# ---------------------------------------------------------------------------------------
# 创建campus_publish表
DROP TABLE IF EXISTS `campus_publish`;
CREATE TABLE `campus_publish`
(
    `publish_id`       CHAR(14)     NOT NULL DEFAULT (CURRENT_TIMESTAMP + 0) COMMENT '发布信息唯一标识符',
    `publisher_id`     CHAR(14)     NOT NULL COMMENT '发布者信息唯一标识符',
    `publisher_tel`    CHAR(11)     NOT NULL COMMENT '发布者联系电话',
    `publish_time`     TIMESTAMP    NOT NULL DEFAULT (CURRENT_TIMESTAMP) COMMENT '信息发布时间戳',
    `publish_type`     INT(1)       NOT NULL COMMENT '发布信息类别',
    `publish_status`   BOOLEAN      NULL     DEFAULT (true) COMMENT '信息是否显示',
    `publish_name`     VARCHAR(20)  NOT NULL COMMENT '物品名称',
    `publish_describe` VARCHAR(500) NULL     DEFAULT ('暂无描述信息') COMMENT '物品描述',
    `publish_cat`      INT(1)       NOT NULL COMMENT '物品分类',
    `publish_Oprice`   FLOAT        NOT NULL COMMENT '物品原价',
    `publish_Nprice`   FLOAT        NOT NULL COMMENT '物品现价',
    `publish_degree`   INT(2)       NOT NULL DEFAULT (9) COMMENT '物品新旧程度',
    `img_url`          VARCHAR(100) NOT NULL COMMENT '物品图片本地相对路径',
    PRIMARY KEY (`publish_id`),
    FOREIGN KEY (`publisher_id`) REFERENCES `campus_user` (`user_id`)
) COMMENT = '发布信息表', DEFAULT CHARSET = utf8;

# ---------------------------------------------------------------------------------------
# 创建campus_order表
DROP TABLE IF EXISTS `campus_order`;
CREATE TABLE `campus_order`
(
    `order_id`     CHAR(32)     NOT NULL COMMENT '订单唯一标识符',
    `goods_id`     CHAR(14)     NOT NULL COMMENT '物品唯一标识符',
    `order_time`   TIMESTAMP    NOT NULL DEFAULT (CURRENT_TIMESTAMP) COMMENT '订单生成时间戳',
    `receiver_id`  CHAR(14)     NOT NULL COMMENT '物品唯一标识符',
    `receiver_tel` CHAR(11)     NOT NULL COMMENT '下单者联系电话',
    `deal_addr`    VARCHAR(200) NOT NULL COMMENT '交易地点',
    `order_status` INT(1)       NOT NULL DEFAULT (3) COMMENT '订单状态',
    PRIMARY KEY (`order_id`),
    FOREIGN KEY (`goods_id`) REFERENCES `campus_publish` (`publish_id`),
    FOREIGN KEY (`receiver_id`) REFERENCES `campus_user` (`user_id`)
) COMMENT = '订单信息表', DEFAULT CHARSET = utf8;

# ---------------------------------------------------------------------------------------
# 创建campus_wallet表
DROP TABLE IF EXISTS `campus_wallet`;
CREATE TABLE `campus_wallet`
(
    `wallet_id`      CHAR(14) NOT NULL COMMENT '用户钱包唯一标识符',
    `user_id`        CHAR(14) NOT NULL COMMENT '用户信息唯一标识符',
    `wallet_balance` FLOAT    NOT NULL DEFAULT (0.00) COMMENT '用户的钱包账户余额',
    `wallet_pwd`     INT(6)   NOT NULL DEFAULT (888888) COMMENT '用户钱包支付密码',
    PRIMARY KEY (`wallet_id`)
) COMMENT = '账户钱包表', DEFAULT CHARSET = utf8;
-- 触发器 --
CREATE TRIGGER trig_insert_user
    AFTER INSERT
    ON `campus_user`
    FOR EACH ROW
    INSERT INTO `campus_wallet`
    values (NEW.user_id, NEW.user_id, default, default);

# ---------------------------------------------------------------------------------------
# 创建campus_chat表
DROP TABLE IF EXISTS `campus_chat`;
CREATE TABLE `campus_chat`
(
    `chat_id`      CHAR(14)     NOT NULL DEFAULT (CURRENT_TIMESTAMP + 0) COMMENT '聊天房间号',
    `msg_id`       INT          NOT NULL AUTO_INCREMENT COMMENT '消息ID',
    `from_id`      CHAR(14)     NOT NULL COMMENT '发消息者ID',
    `chat_content` VARCHAR(500) NULL COMMENT '消息内容',
    `send_time`    TIMESTAMP    NOT NULL DEFAULT (CURRENT_TIMESTAMP) COMMENT '消息发送时间戳',
    `to_id`        CHAR(14)     NOT NULL COMMENT '收消息者ID',
    UNIQUE KEY (`msg_id`),
    PRIMARY KEY (`chat_id`),
    FOREIGN KEY (`from_id`) REFERENCES `campus_user` (`user_id`),
    FOREIGN KEY (`to_id`) REFERENCES `campus_user` (`user_id`)
) COMMENT = '交易私聊表', DEFAULT CHARSET = utf8;

# ---------------------------------------------------------------------------------------
# 创建campus_notice表
DROP TABLE IF EXISTS `campus_notice`;
CREATE TABLE `campus_notice`
(
    `order_id`          CHAR(32)     NOT NULL COMMENT '订单唯一标识符',
    `opt_time`          TIMESTAMP    NOT NULL DEFAULT (CURRENT_TIMESTAMP) COMMENT '操作时间戳',
    `publisher_id`      CHAR(14)     NOT NULL COMMENT '发布者信息唯一标识符',
    `receiver_id`       CHAR(14)     NOT NULL COMMENT '物品唯一标识符',
    `order_status` INT(1)       NOT NULL DEFAULT (3) COMMENT '订单状态',
    PRIMARY KEY (`order_id`),
    FOREIGN KEY (`order_id`) REFERENCES `campus_order` (`order_id`),
    FOREIGN KEY (`publisher_id`) REFERENCES `campus_user` (`user_id`),
    FOREIGN KEY (`receiver_id`) REFERENCES `campus_user` (`user_id`)
) COMMENT = '订单通知表', DEFAULT CHARSET = utf8;
```



#### create_demo_data.sql文件

```sql
# 校园二手交易平台------campus_sec_deal测试脚本--------------------------------------
# 作者: Colyn         日期: 2022-09-12
# 数据库: MySQL       编码: utf8mb4      引擎: InnoDB      排序: utf8mb4_0900_ai_ci
# ------------------------------------------------------------------------------
# _________
# \_   ___ \______    _____ ______  __  __   ______
#  /    \  \/\__  \  /     \ \___ \ |  ||  \/  ___/
#  \     \____/ __ \|  Y Y  \  |_\ \|  |_|  /\___ \
#   \______  (____  /__|_|  /|   __/|_____//____/ /
#          \/     \/      \/ |__|               \/
# ------------------------------------------------------------------------------

-- DATABASE DEMO TEST --
USE campus_sec_deal;

# #添加campus_user表数据------------------------------------------------------------
INSERT INTO `campus_user`
VALUES  ('20220921112424', '汪汪队睡大觉', default, '18282828282', 'sdj@foxmail.com', default, default, 'Admin123'),
        ('20220922034526', '汪汪队离大谱', default, '18080808080', 'ldp@foxmail.com', default, default, 'Admin123'),
        ('20220922154423', '汪汪队立大功', default, '18181818181', 'ldg@foxmail.com', default, default, 'Admin123'),
        ('20220923080814', '汪汪队吹大牛', default, '17979797979', 'cdn@foxmail.com', default, default, 'Admin123'),
        ('20220924120845', '汪汪队熬大夜', default, '18383838383', 'ady@foxmail.com', default, default, 'Admin123');
SELECT * FROM `campus_user`;

# #添加campus_publish表数据------------------------------------------------------------
INSERT INTO `campus_publish`
VALUES  ('20220924114523', '20220921112424', '18282828282', default, 0, default, '二手华为P50', default, 0, 6999.10, 3999.20, default, '/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png'),
        ('20220921112424', '20220922034526', '18080808080', default, 1, default, '二手联想拯救者', default, 0, 11999.00, 5999.00, default, '/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png');
SELECT * FROM `campus_publish`;

# #添加campus_order表数据------------------------------------------------------------
INSERT INTO `campus_order`
VALUES  ('f1c92cf46a2546d0633c46e7e2fa1bf7', '20220924114523', default, '20220923080814', '17979797979', '美利坚合众国华盛顿特区宾夕法尼亚大道1600号', default),
        ('14fa4a97f9d547b780cbd375d400a6ee', '20220921112424', default, '20220924120845', '18383838383', '美利坚合众国华盛顿特区宾夕法尼亚大道1600号', default);
SELECT * FROM `campus_order`;
#
#添加campus_chat表数据------------------------------------------------------------
INSERT INTO `campus_chat`
VALUES (default, default, '20220921112424', '抓你抓你咯！', default, '20220922154423');
SELECT * FROM `campus_chat`;
```



## RESTful API

### 使用原则

1.因为是前后端分离项目，路由转发、操作权限控制均由前端自行按照业务逻辑编写相应代码实现，后端仅提供`API`调用和数据处理、返回数据或状态。

2.前后端交互采用`AJAX`方式，`Vue.js`可以使用`axios`进行交互，数据格式为`json`格式，具体通用样式如下：

```json
{
    'code' : '<staus_code>',				//状态码，整数类型，例如：200
    'msg' : '<describe>',				//返回状态描述，例如：success
    'data' : [								//返回的数据，可能为NULL，也可能是单个或多个对象
        {
            'key' : 'value' 
        },
        {
            'key' : 'value'
        }
    ]
}
```

3.前后端实现登录访问控制用的是`JWT`技术，也就是前端登陆时会向后端发送登录验证信息，后端校验通过后会返回`token`，前端回调后保存`token`到本地，下次再次调用`API`时在`header`里携带该`token`，注意：`token`值会过期，若过期后，前端需要通过过滤器及路由控制转发到用户登录页，要求用户登录后操作。

**4.为了保障后端`API`安全，前端每次请求`API`时须携带`token`值进行校验，校验通过后才能正常调用`API`，否则返回错误信息。提交信息前前端须校验数据合法性，不要给后端提交无效信息。**

5.`token`里已经写入了用户`ID`，即`user_id`，因此只需要不涉及到身份标识的操作前端无需提交`user_id`。

6.前端提交参数一般有2种方式：

	- 请求头(headers);
	- URL参数(params)；
	- 请求体(body)。



### 返回状态码

```properties
    /**
     * 此类用于设置RESTful API返回状态码规范
     */

    /**
     * 操作成功
     **/
    OPT_SUCCESS = 200;

    /**
     * token校验失败
     **/
    TOKEN_ERR = 401;

    /**
     * 信息错误
     **/
    INFO_ERR = 402;

    /**
     * 信息警告
     **/
    INFO_WARN = 403;

    /**
     * 信息非法
     **/
    INFO_ILLEGAL = 404;

    /**
     * 信息提示
     **/
    INFO_TIPS = 405;

    /**
     * 信息存在
     **/
    INFO_EXIST = 406;

    /**
     * 信息不存在
     **/
    INFO_NOT_EXIST = 407;

    /**
     * 操作失败
     **/
    OPT_FAIL = 408;

    /**
     * 系统错误
     **/
    SYS_ERR = 500;
```





### 验证码

- 回调：`GET /api/v1/ver_code`

- 请求参数: 无

- 返回值

```json
//成功返回
{
    'code' : 200,
    'msg' : 'success',
    'data' : 
        {
            'ver_code' : '2Gd4'	//返回4为字符串构成的验证码
        }
}
```

- 是否需要携带`token`：否



### 图片上传

- 回调：`POST /api/v1/upload`
- 请求参数：1.图片文件，2.图片属性，图片属性在json里携带如下信息：

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'img_type' : 0	//0:用户头像，1:商品图片，2:征品图片
}
```

将文件和`json`一并上传到后端。

- 返回值

```json
//上传成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : 
        {
            'img_url' : '<img_file_url>',		//返回本地上传图片的相对路径，例如：/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png 
        }
}

//图片不符合要求
{
    'code' : OPT_FAIL,
    'msg' : '图片上传失败',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}
```

- 是否需要携带`token`：是



### 注册

注意：注册时前端除了要校验输入是否合法以外，还应判断所输入的电话和邮箱是否已经有人注册，在用户输入时可以调用如下`API`判断：

具体见[验证用户信息](#验证用户信息)部分详细说明。

只有校验数据合法性及判断电话和邮箱未被注册时，前端才可以提交注册信息到后端，具体调用说明如下：

- 回调：`POST /api/v1/register`
- 请求参数

```json
//DEMO
//请求体
{
    'user_name' : '汪汪队睡大觉',					//用户昵称
    'user_tel' : '18080808080',					//用户电话
    'user_mail' : 'colyn@foxmail.com',			//用户邮箱
    'user_pwd' : 'Admin123'						//登录密码
}
```

- 返回值

```json
//注册成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//注册失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，注册失败',
    'data' : null
}
```

- 是否需要携带`token`：是



### 找回密码

找回密码需=需要填写完整的用户信息，前端校验数据合法后，发送到后端，后端判断数据的健全性，若符合改密条件，则给予改密操作，并返回状态。

- 回调：`PUT /api/v1/reset_pwd`
- 请求参数

```json
//DEMO
//请求体
{
    'user_id' : '2022016170305',
    'user_tel' : '18080808080',
    'user_mail' : 'colyn@foxmail.com',
    'new_pwd' : 'Google123'
}
```

- 返回值

```json
//DEMO
//重置成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'new_pwd' : '<new_pwd>'	//返回修改后的密码
    }
}

//填写信息错误
{
    'code' : INFO_ERR,
    'msg' : '填写信息错误',
    'data' : null
}

//重置失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，找回密码失败',
    'data' : null
}
```

- 是否需要携带`token`：否



### 获取用户简介

即商城首页或其他页面可以看到该平台用户个人简介的`API`。

- 回调：`GET/api/v1/get_user_info`
- 请求参数

```json
//DEMO
//请求头
{
    'user_id' : '20220926112342'
}
```

- 返回值

```json
//DEMO
//获取成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'userName' : '汪汪队睡大觉',
        'userSign' : 'Oops, this guy is lazy.',
        'imgUrl' : '/imgs/0/ae089160-bc9a-4fbd-80b1-06ed625efe6e.jpg'
    }
}

//填写信息错误
{
    'code' : INFO_NOT_EXIST,
    'msg' : '找不到该用户信息',
    'data' : null
}
```

- 是否需要携带`token`：否



### 登录

注意：登录时，用户可通过ID、电话、或邮箱其一作为登录凭证，因此上传的时候需要同时上传`user_id`、`user_tel`、`user_mail`这三个键，用户仅需要输入其一的值进行提交就行，如下：

- 回调：`POST /api/v1/login`
- 请求参数

```json
//DEMO
//请求体
{
    'user_id' : null,				//user_id、user_tel、user_mail三选一
    'user_tel' : '18080808080',
    'user_mail' : null,
    'user_pwd' : 'Admin123'			//登录密码
}
```

- 返回值

```json
//DEMO
//登录成功
{
    "code": 200,
    "msg": "success",
    "data": {
        "user": {
            "userId": "20220920192450",
            "userName": "汪汪队睡大觉",
            "userTime": "2022-09-20",
            "userTel": "18080808080",
            "userMail": "colyn@foxmail.com",
            "userSign": "这个人很懒，什么都没写",
            "imgUrl": "/imgs/0/ae089160-bc9a-4fbd-80b1-06ed625efe6e.jpg"
        },
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX1lkIjoiMjAyMjA5MjAxOTI4NTAiLCJleHAiOjE2NjQzNDgxNTJ9.sHVdokO5XzBNovtXy0bW9fdu3S3oU-qTGUb3X51lGqI"
    }
}

//登陆失败
{
    'code' : INFO_ILLEGAL,
    'msg' : '认证信息错误，登陆失败',
    'data' : null
}
```

- 是否需要携带`token`：否



### 修改个人信息

#### 修改头像

具体见[图片上传](#图片上传)部分的描述说明。



#### 通用接口

下述的修改操作遵从`RESTful`设计原则，统一`API`为：`/api/v1/modify/{options_property}`,此处的`options_property`可以有如下6个值：

```yaml
- user_tel
- user_mail
- user_sign
- login_pwd
- pay_pwd
- publish
```

其中，`publish`见[修改发布](修改发布)部分的详细说明。

#### 1.修改电话

- 回调：`PUT /api/v1/modify/user_tel`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//URL的Params里
{
    'user_tel' : '18282828282'	//要修改的电话号
}
```

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'user_tel' : '<user_tel>'	//返回修改后的电话
    }
}

//token错误
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//该号码已存在
{
    'code' : INFO_EXIST,
    'msg' : '该号码已存在',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，电话修改失败',
    'data' : null
}

//号码不可为空
{
    'code' : INFO_WARN,
    'msg' : '号码不可为空',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 2.修改邮箱

- 回调：`PUT /api/v1/modify/user_mail`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//URL的Params里
{
    'user_mail' : 'colyn@foxmail.com'	//要修改的邮箱号
}
```

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'user_mail' : '<user_mail>'	//返回修改后的邮箱
    }
}

//token错误
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

///该邮箱已存在
{
    'code' : INFO_EXIST,
    'msg' : '该邮箱已存在',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，邮箱修改失败',
    'data' : null
}

//邮箱不可为空
{
    'code' : INFO_WARN,
    'msg' : '邮箱不可为空',
    'data' : null
}
```

- 是否需要携带`token`：是

#### 3.修改签名

- 回调：`PUT /api/v1/modify/user_sign`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//URL的Params里
{
    'user_sign' : '日拱一卒，功不唐捐'	//要修改的签名
}
```

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'user_sign' : '<user_sign>'	//返回修改后的签名
    }
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，签名修改失败',
    'data' : null
}

//签名不可为空
{
    'code' : INFO_WARN,
    'msg' : '签名不可为空',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 4.修改登录密码

- 回调：`PUT /api/v1/modify/user_pwd`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'Ologin_pwd' : 'Admin123',	//原密码
    'Nlogin_pwd' : 'Google123'	//新密码
}
```

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//修改失败
{
    'code' : INFO_ERR,
    'msg' : '信息填写错误',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，修改失败',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 5.修改支付密码

- 回调：`PUT /api/v1/modify/pay_pwd`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'Opay_pwd' : 123456,	//原密码
    'Npay_pwd' : 888888	//新密码
}
```

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//修改失败
{
    'code' : INFO_ERR,
    'msg' : '信息填写错误',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，修改失败',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 6. 修改用户昵称

- 回调：`PUT /api/v1/modify/user_name`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//URL的Params里
{
    'user_name' : '李华'	//要修改的昵称
}
```

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'user_name' : '<user_name>'	//返回修改后的签名
    }
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，昵称修改失败',
    'data' : null
}

//签名不可为空
{
    'code' : INFO_WARN,
    'msg' : '昵称不可为空',
    'data' : null
}
```

- 是否需要携带`token`：是



### 验证用户信息

#### 通用接口

下述的验证操作遵从`RESTful`设计原则，统一`API`为：`/api/v1/check/{options_property}`,此处的`options_property`可以有如下4个值：

```yaml
- user_tel
- user_mail
- user_id
- publish_order
- user_wallet
```

#### 1.电话号验证

- 回调：`GET /api/v1/check/user_tel`
- 请求参数：电话号（长度为11的字符串）

```json
//DEMO
//请求头参数
{
    'user_tel' : '18080808080'
}
```

- 返回值

```json
//号码有效
{
    'code' : INFO_NOT_EXIST,
    'msg' : '该号码不存在',
    'data' : null
}

//号码无效
{
    'code' : INFO_EXIST,
    'msg' : '该号码已存在',
    'data' : null
}

//信息不不为空
{
    'code' : INFO_WARN,
    'msg' : '号码不可为空',
    'data' : null
}
```

- 是否需要携带`token`：否



#### 2.邮箱号验证

- 回调：`GET /api/v1/check/user_mail`
- 请求参数：电话号（长度为6-20的字符串）

```json
//DEMO
//请求头参数
{
    'user_mail' : 'colyn@foxmail.com'
}
```

- 返回值

```json
//号码有效
{
    'code' : INFO_NOT_EXIST,
    'msg' : '该邮箱不存在',
    'data' : null
}

//号码无效
{
    'code' : INFO_EXIST,
    'msg' : '该邮箱已存在',
    'data' : null
}

//信息不不为空
{
    'code' : INFO_WARN,
    'msg' : '邮箱不可为空',
    'data' : null
}
```

- 是否需要携带`token`：否



#### 3.用户ID验证

- 回调：`GET /api/v1/check/user_id`
- 请求参数：电话号（长度为6-20的字符串）

```json
//DEMO
//请求头参数
{
    'user_id' : '2022016170305'
}
```

- 返回值

```json
//号码有效
{
    'code' : INFO_NOT_EXIST,
    'msg' : '该邮箱不存在',
    'data' : null
}

//号码无效
{
    'code' : INFO_EXIST,
    'msg' : '该邮箱已存在',
    'data' : null
}

//信息不不为空
{
    'code' : INFO_WARN,
    'msg' : '用户ID不可为空',
    'data' : null
}
```

- 是否需要携带`token`：否



#### 4.发布订单验证

该接口用于验证所发布的信息是否已经生成订单，若已经生成订单，则前端须屏蔽发布管理中的发布信息，只有未生成订单时用户才可进行编辑。

- 回调：`GET /api/v1/check/publish_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'publish_id' : '20220916191116'
}
```

- 返回值

```json
//未生成订单
{
    'code' : INFO_NOT_EXIST,
    'msg' : '未生成订单',
    'data' : null
}

//未生成订单
{
    'code' : INFO_EXIST,
    'msg' : '已生成订单',
    'data' : null
}

//信息不不为空
{
    'code' : INFO_WARN,
    'msg' : '物品ID不可为空',
    'data' : null
}
```

- 是否需要携带`token`：否



#### 5.用户余额验证

用户支付的时候需要先验证用户余额是否足以支付。

- 回调：`GET /api/v1/check/user_wallet`
- 请求参数

```json
//DEMO
//请求头参数
{
    'user_id' : '2022016170305'
}
```

- 返回值

```json
//成功返回
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'wallet_balance' : 235.64	//用户余额
    }
}

//信息未找到
{
    'code' : INFO_NOT_EXIST,
    'msg' : '未找到该用户信息',
    'data' : null
}

//信息不不为空
{
    'code' : INFO_WARN,
    'msg' : '用户ID不可为空',
    'data' : null
}
```

- 是否需要携带`token`：否



### 发布管理

#### 通用接口

下述的修改操作遵从`RESTful`设计原则，统一`API`为：`/api/v1/publish/{options_property}`,此处的`options_property`可以有如下6个值：

```yaml
- post
- info
- modify
- delete
```



#### 1.发布物品信息

信息分为商品信息和征品信息。发布信息时，当用户点击`[提交]`按钮时，前端首先要校验数据合法性，若数据合法，前端应先压缩图片，然后调用[文件上传](#文件上传)接口上传图片，回调后端返回的图片保存地址，将该地址封装到物品信息里进行提交。

- 回调：`POST /api/v1/publish/post_info`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'publisher_id' : '20220916172738',						//信息发布者的ID
    'publisher_tel' : '18282828282',
    'publish_type' : 0,										//物品信息属性，0为商品，1为征品
    'publish_name' : '二手菠萝P50 5G手机',				   	//物品名称
    'publish_describe' : '美国有苹果，中国有菠萝，菠萝手机！',	//物品描述
    'publish_cat' : 0,										//物品分类，0-9对应不同分类，比如此处的为数码产品
    'publish_Oprice' : 6999.00,								//物品原价
    'publish_Nprice' : 1999.00,								//物品现价
    'publish_degree' : 9,									//9成新
    'img_url' : '/imgs/1/b76f04ba-94e6-0303-f078-f75d452b30a5.png'	//物品图片
}
```

- 返回值

```json
//写入成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'publish_id' : '<publish_id>'	//返回创建的物品信息ID
    }
}

//发布失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，发布失败',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 2.获取物品信息

- 回调：`GET /api/v1/publish/get_info`
- 请求参数：分两种情况：首页获取发布信息及用户获取自己的发布信息

	- - 用户获取自己的信息

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}
```

- - 首页获取发布信息

```json
//DEMO
//请求头参数
{
    'token' : null	//token值
}
```



- 返回参数

```json
{
    "data": [
        {
            "publishId": "20220921112424",
            "publisherId": "20220922034526",
            "publisherTel": "18080808080",
            "publishTime": "2022-09-24T12:19:08",
            "publishType": 1,
            "publishStatus": true,
            "publishName": "二手联想拯救者",
            "publishDescribe": "暂无描述信息",
            "publishCat": 0,
            "publishOprice": 11999,
            "publishNprice": 5999,
            "publishDegree": 9,
            "imgUrl": "/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png"
        },
        {
            "publishId": "20220924114523",
            "publisherId": "20220921112424",
            "publisherTel": "18282828282",
            "publishTime": "2022-09-24T12:19:08",
            "publishType": 0,
            "publishStatus": true,
            "publishName": "二手华为P50",
            "publishDescribe": "暂无描述信息",
            "publishCat": 0,
            "publishOprice": 6999.1,
            "publishNprice": 3999.2,
            "publishDegree": 9,
            "imgUrl": "/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png"
        }
    ],
    "code": 200,
    "msg": "success"
}

//查询失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，查询失败',
    'data' : null
}
```

- 是否需要携带`token`：否



#### 编辑发布

编辑发布信息前，需要调用[发布订单验证](发布订单验证)部分的接口验证是否存在订单，如果存在，这前端需要屏蔽修改权限。若不存在，才可以对发布信息进行编辑，编辑包括：

1.修改发布信息

2.删除发布信息



#### 1.修改发布

- 回调：`PUT /api/v1/publish/modify_info`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'publish_id' : '20220916172738',						//物品ID
    'publisher_id' : '20220918193255',						//发布者ID
    'publisher_tel' : '18282828282',						//发布者电话
    'publish_type' : 0,										//物品信息属性，0为商品，1为征品
    'publish_name' : '二手菠萝P50 5G手机',				   	//物品名称
    'publish_describe' : '美国有苹果，中国有菠萝，菠萝手机！',	//物品描述
    'publish_cat' : 0,										//物品分类，0-9对应不同分类，比如此处的为数码产品
    'publish_Oprice' : 6999.00,								//物品原价
    'publish_Nprice' : 1999.00,								//物品现价
    'publish_degree' : 9,									//9成新
    'img_url' : '/imgs/1/b76f04ba-94e6-0303-f078-f75d452b30a5.png'	//物品图片
}
```

注意：该请求体内的`json`对象里比**[发布信息](发布信息)**的`json`对象多一个`publish_id`键值对。

- 返回值

```json
//修改成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//无权修改
{
    'code' : INFO_EXIST,
    'msg' : '无权修改',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//修改失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，修改失败',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 2.删除发布

- 回调：`DELETE /api/v1/publish/delete_info`

- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'publish_id' : '20220916172738',						//物品ID
}
```

- 返回值

```json
//删除成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//无权删除
{
    'code' : INFO_EXIST,
    'msg' : '无权删除',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//删除失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，删除失败',
    'data' : null
}
```

- 是否需要携带`token`：是



### 订单管理

订单管理包括：

- 订单生成
- 订单状态

#### 通用接口

下述的验证操作遵从`RESTful`设计原则，统一`API`为：`/api/v1/order/{options_property}`,此处的`options_property`可以有如下5个值：

```yaml
- gen_order
- get_order
- pay_order
- cancel_order
- over_order
```



#### 1.订单生成

- 回调：`POST /api/v1/order/gen_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'publish_id' : '',										//下单的物品ID
    'receiver_id' : '',										//下单者ID
    'receiver_tel' : '',									//下单者电话
    'deal_addr' : ''										//交易地点
}
```

- 返回值

```json
//下单成功，已付款
{
    'code' : 200,
    'msg' : 'success',
    'data' : {
        'order_id' : '37c92cf46a2546d0633c46e7e2fa1bcb'		//返回订单ID
    }
}

//如果是发布者本人下单
{
    'code' : INFO_ILLEGAL,
    'msg' : '不能下单自己发布的物品',
    'data' : null
}

//下单成功，未付款
{
    'code' : INFO_WARN,
    'msg' : '余额不足，未付款',
    'data' : {
        'order_id' : '37c92cf46a2546d0633c46e7e2fa1bcb'		//返回订单ID
    }
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//下单失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，下单失败',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 2.获取订单信息

- 回调：`GET /api/v1/order/get_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}
```

- 返回值

```json
//成功获取
{
    "data": {
        "receive": [							//该用户下单物品的订单
            {
                "publishId": "20220924114523",
                "publisherId": "20220921112424",
                "publisherTel": "18282828282",
                "publishTime": "2022-09-24T12:19:08",
                "publishType": 0,
                "publishStatus": true,
                "publishName": "二手华为P50",
                "publishDescribe": "暂无描述信息",
                "publishCat": 0,
                "publishOprice": 6999.1,
                "publishNprice": 3999.2,
                "publishDegree": 9,
                "imgUrl": "/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png",
                "orderId": "f1c92cf46a2546d0633c46e7e2fa1bf7",
                "goodsId": "20220924114523",
                "orderTime": "2022-09-24T12:19:08",
                "receiverId": "20220923080814",
                "receiverTel": "17979797979",
                "dealAddr": "美利坚合众国华盛顿特区宾夕法尼亚大道1600号",
                "orderStatus": 3
            }
        ],
        "publish": null					//该用户发布的物品被别人下单的订单
    },
    "code": 200,
    "msg": "success"
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//找不到相关订单
{
    'code' : INFO_NOT_EXIST,
    'msg' : '找不到相关订单',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 3.支付订单

- 回调：`POST /api/v1/order/pay_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'pay_pwd' : '888888',								//支付密码
    'order_id' : '37c92cf46a2546d0633c46e7e2fa1bcb'		//要支付的订单ID
}
```

- 返回值

```json
//支付成功
{
    'code' : 200,
    'msg' : 'success',		//订单状态改变
    'data' : null
}

//支付密码错误
{
    'code' : INFO_ERR,
    'msg' : '密码错误',		//账单状态还是待付款
    'data' : null
}

//账户余额不足
{
    'code' : INFO_WARN,
    'msg' : '余额不足',		//账单状态还是待付款
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',		//账单状态还是待付款
    'data' : null
}

//支付失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，支付失败',
    'data' : null
}

//无权支付
{
    'code' : OPT_FAIL,
    'msg' : '你无需支付',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 4.取消订单

注意：仅下单方可取消订单。

- 回调：`PUT /api/v1/order/cancel_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'user_id' : '20220917202925',						//下单者ID
    'order_id' : '37c92cf46a2546d0633c46e7e2fa1bcb'		//要取消的订单ID
}
```

- 返回值

```json
//取消成功
{
    'code' : 200,
    'msg' : 'success',					//订单状态改变
    'data' : null
}

//无权操作
{
    'code' : INFO_ILLEGAL,
    'msg' : '无权操作',					 //订单状态未改变
    'data' : null
}

//该订单已完成，不可取消订单
{
    'code' : INFO_WARN,
    'msg' : '该订单已完成，不可取消订单',	//订单状态未改变
    'data' : null
}

//该订单已取消，不可重复操作
{
    'code' : OPT_FAIL,
    'msg' : '该订单已取消，不可重复操作',	//订单状态未改变
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',			//订单状态未改变
    'data' : null
}

//取消失败
{
    'code' : SYS_ERR,
    'msg' : '系统出错，取消失败',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 5.完成订单

`{完成订单}`操作仅只能下单方进行操作，发布方无权操作。这里分2种情况：

1.如果订单产品是二手商品，则仅买家有权限点击`[完成订单]`。当买家点击下单以后，平台会从公账中划款给卖家。

2.如果订单产品是二手征品，则仅卖家有权限点击`[完成订单]`。当卖家点击完成订单的时候，平台会从买家账号上划款给卖家，若买家余额不足，则无法完成订单。

- 回调：`PUT /api/v1/order/over_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'user_id' : '20220917202925',						//下单者ID
    'order_id' : '37c92cf46a2546d0633c46e7e2fa1bcb'		//要完成的订单ID
}
```

- 返回值

```json
//完成成功
{
    'code' : 200,
    'msg' : 'success',						//订单状态改变
    'data' : null
}

//无权操作
{
    'code' : INFO_ILLEGAL,
    'msg' : '无权操作',						//订单状态未改变
    'data' : null
}

//订单状态不符合取消条件
{
    'code' : IINFO_WARN,
    'msg' : '订单状态不符合取消条件',						//订单状态为"待交易"才可结束订单
    'data' : null
}

//钱包余额不足，无法完成订单
{
    'code' : OPT_FAIL,
    'msg' : '钱包余额不足，无法完成订单',						//针对征品订单，买家钱不够
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',				//订单状态未改变
    'data' : null
}

//操作失败
{
    'code' : SYS_ERR,
    'msg' : '系统错误，操作失败',
    'data' : null
}
```

- 是否需要携带`token`：是



### 钱包账户

#### 通用接口

下述的验证操作遵从`RESTful`设计原则，统一`API`为：`/api/v1/wallet/{options_property}`,此处的`options_property`可以有如下2个值：

```yaml
- charge_wallet
- withdraw_wallet
```



#### 1.余额充值

- 回调：`POST /api/v1/wallet/charge_wallet`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'wallet_pwd' : 888888,								//支付密码
    'charge_money' : 200.00								//要充值的金额
}
```

- 返回值

```json
//充值成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//充值失败
{
    'code' : INFO_ERR,
    'msg' : '支付密码错误',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//充值失败
{
    'code' : SYS_ERR,
    'msg' : '系统错误，充值失败',
    'data' : null
}
```

- 是否需要携带`token`：是



#### 2.余额提现

- 回调：`POST /api/v1/wallet/withdraw_wallet`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'wallet_pwd' : 888888,								//支付密码
    'withdraw_money' : 200.00								//要提现的金额
}
```

- 返回值

```json
//提现成功
{
    'code' : 200,
    'msg' : 'success',
    'data' : null
}

//提现失败
{
    'code' : 409,
    'msg' : '支付密码错误',
    'data' : null
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//提现失败
{
    'code' : SYS_ERR,
    'msg' : '系统错误，提现失败',
    'data' : null
}
```

- 是否需要携带`token`：是



### 交易私聊

此部分使用`Websocket`协议，不同于`http`协议，因此`API`表示方法会有所不同。

该部分`API`支持离线消息缓存及推送，以及在线消息推送。

- 回调：`ws /api/v1/ws/chat/{user_id}`

  例如：`ws://api/v1/chat/20221002190342`

- 请求参数：

```json
//DEMO
//格式：from_id@to_id@msg
20220924120845@20220923080814@晚安玛卡巴卡
```

- 返回值：

```json
//ws服务器会根据uid将信息推送到对应的客户端上
[2022-09-22 19:07:35] 汪汪队熬大夜: 晚安玛卡巴卡
```

- 是否需要携带`token`：否



### 订单提醒

此部分使用`Websocket`协议，不同于`http`协议，因此`API`表示方法会有所不同。

该部分`API`支持离线消息缓存及推送，以及在线消息推送。

- 回调：`ws /api/v1/ws/notice/{user_id}`

  例如：`ws://api/v1/notice/20221002190342`

- 请求参数：无

- 返回值：

```json
//有订单
您有新的订单！

//无订单，则无响应内容
```

- 是否需要携带`token`：否



### 物品搜索

- 回调：`GET /api/v1/search/get_publish`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'keywords': '二手' // 搜索关键词
}
```

- 返回值

```json
{
    "data": [
        {
            "publishId": "20220921112424",
            "publisherId": "20220922034526",
            "publisherTel": "18080808080",
            "publishTime": "2022-09-24T12:19:08",
            "publishType": 1,
            "publishStatus": true,
            "publishName": "二手联想拯救者",
            "publishDescribe": "暂无描述信息",
            "publishCat": 0,
            "publishOprice": 11999,
            "publishNprice": 5999,
            "publishDegree": 9,
            "imgUrl": "/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png"
        },
        {
            "publishId": "20220924114523",
            "publisherId": "20220921112424",
            "publisherTel": "18282828282",
            "publishTime": "2022-09-24T12:19:08",
            "publishType": 0,
            "publishStatus": true,
            "publishName": "二手华为P50",
            "publishDescribe": "暂无描述信息",
            "publishCat": 0,
            "publishOprice": 6999.1,
            "publishNprice": 3999.2,
            "publishDegree": 9,
            "imgUrl": "/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png"
        }
    ],
    "code": 200,
    "msg": "success"
}

// 查询失败
{
    'code' : SYS_ERR,
    'msg' : '系统错误，提现失败',
    'data' : null
}
```

- 是否需要携带`token`：否

### 订单搜索

- 回调：`GET /api/v1/search/get_order`
- 请求参数

```json
//DEMO
//请求头参数
{
    'token' : 'eyAKInR5cCI6ICJKV1QiLCAKImFsZyI6ICJIUzI1NiIKfSAK'	//token值
}

//请求体
{
    'keywords': '二手' // 搜索关键词
}
```

- 返回值

```json
//成功获取
{
    "data": {
        "receive": [							//该用户下单物品的订单
            {
                "publishId": "20220924114523",
                "publisherId": "20220921112424",
                "publisherTel": "18282828282",
                "publishTime": "2022-09-24T12:19:08",
                "publishType": 0,
                "publishStatus": true,
                "publishName": "二手华为P50",
                "publishDescribe": "暂无描述信息",
                "publishCat": 0,
                "publishOprice": 6999.1,
                "publishNprice": 3999.2,
                "publishDegree": 9,
                "imgUrl": "/imgs/0/37c92cf4-6a25-46d0-633c-46e7e2fa1bcb.png",
                "orderId": "f1c92cf46a2546d0633c46e7e2fa1bf7",
                "goodsId": "20220924114523",
                "orderTime": "2022-09-24T12:19:08",
                "receiverId": "20220923080814",
                "receiverTel": "17979797979",
                "dealAddr": "美利坚合众国华盛顿特区宾夕法尼亚大道1600号",
                "orderStatus": 3
            }
        ],
        "publish": null					//该用户发布的物品被别人下单的订单
    },
    "code": 200,
    "msg": "success"
}

//请求出错
{
    'code' : TOKEN_ERR,
    'msg' : 'token错误，请登录',
    'data' : null
}

//找不到相关订单
{
    'code' : INFO_NOT_EXIST,
    'msg' : '找不到相关订单',
    'data' : null
}
```

- 是否需要携带`token`：是



## 项目结构

```yaml
# 校园二手交易平台后端项目文件结构
# 项目名：campus_sec_deal
# edu.njust.campus_sec_deal

- src
	- test.java.edu.njust.campus_sec_deal
		CampusSecDealApplicationTests.java											# 单元测试
		
	- main
		- java.edu.njust.campus_sec_deal										# 项目包		
			- config															# 配置文件类
				ImgTypeConf.java													# 图片上传配置文件 
				ReturnCodeConf.java													# API返回状态码配置文件
				UserTypeConf.java													# 用户信息类型配置文件
				WSConf.java															# WebSocket拦截器
					
			- controller														# 模型视图控制器类
				CheckInfoController.java 											# 信息验证API
				ImgUploadController.java											# 图片上传API
				OrderManageController.java											# 订单管理模块API
				PublishManageController.java										# 发布管理模块API
				UserManageController.java											# 用户管理模块API
				UserModifyController.java											# 用户信息修改API
				VerificationCodeController.java										# 验证码API
				WalletManageController.java											# 钱包管理模块API
				WSChatController.java												# WebSocket聊天API
				WSNoticeController.java												# WebSocket站内信API
				SearchController.java												# 信息搜索查询API
					
			- entity															# 实体类
				CampusChat.java														# 聊天Model
				CampusNotice.java													# 通知Model
				CampusOrder.java													# 订单Model
				CampusPublish.java													# 发布Model
				CampusUser.java														# 用户Model
				CampusWallet.java													# 钱包Model
				PublishCoOder.java													# 发布绑定订单Model
			
			- mapper															# 持久层映射类
				CampusChatMapper.java												# 聊天Mapper
				CampusChatMapper.xml												# 聊天Mapper映射
				CampusNoticeMapper.java												# 通知Mapper
				CampusNoticeMapper.xml												# 通知Mapper映射
				CampusOrderMapper.java												# 订单Mapper
				CampusOrderMapper.xml												# 订单Mapper映射
				CampusPublishMapper.java											# 发布Mapper
				CampusPublishMapper.xml												# 发布Mapper映射
				CampusUserMapper.java												# 用户Mapper
				CampusUserMapper.xml												# 用户Mapper映射
				CampusWalletMapper.java												# 钱包Mapper
				CampusWalletMapper.xml												# 钱包Mapper映射
			
			- service															# 服务层类
				CampusChatService.java												# 聊天Serivce
				CampusNoticeService.java											# 通知Service
				CampusOrderService.java												# 订单Service
				CampusPublishService.java											# 发布Service
				CampusUserService.java												# 用户Service
				CampusWalletService.java											# 钱包Service
				CampusSearchService.java											# 搜索Service
				
				- impl															# 服务层实现类
					CampusChatServiceImpl.java										# 聊天Serivce实现
					CampusNoticeServiceImpl.java									# 通知Service实现
					CampusOrderServiceImpl.java										# 订单Service实现
					CampusPublishServiceImpl.java									# 发布Service实现
					CampusUserServiceImpl.java										# 用户Service实现
					CampusWalletServiceImpl.java									# 钱包Service实现
					CampusSearchServiceImpl.java									# 搜索Service实现
					
			- utils																# 自定义工具类
				FileUploadUtil.java													# 文件上传
				JsonResultUtil.java													# API返回json格式封装
				JWTUtil.java														# JWT token生成与校验
				RandomDataUtil.java													# 随机数据生成
			
			CampusSecDealApplication.java											# SpringBoot启动器
				
		
		- resources																# 资源目录
			- META-INF															# 元数据目录
				additional-spring-configuration-metadata.json						# 自定义元数据
			application.properties													# 环境配置文件
			
pom.xml																				# 项目配置文件
```









  
