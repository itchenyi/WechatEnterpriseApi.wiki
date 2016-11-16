## 应用管理

### 新增应用
##### 显然需要先获取app_id, app_key, app_token
```
Put: http://coreos.me/api/$app_name

Body(Json)
{
	"app_desc": "",
	"app_id": "",
	"app_key": "",
	"app_token": ""
}
```

#### 获取应用详情
```
Get: http://coreos.me/api/$app_name

Response(Json)
{
  "app_desc": "",
  "app_id": "",
  "app_key": "",
  "app_name": "",
  "app_token": "",
  "id": ""
}
```

#### 更新应用
```
Post: http://coreos.me/api/$app_name

Body(Json)
{
	"app_desc": "",
	"app_id": "",
	"app_key": "",
	"app_token": ""
}
```

#### 删除应用
```
Delete: http://coreos.me/api/$app_name
```


## 用户管理

### 新增用户
#### 用户需要关联部门和应用, 是发送消息的关键, 由于我司采用Ldap 的方式来管理用户信息, 故此这里尽可能的减少的信息在接口层面的传递.
```
Put: http://coreos.me/api/$app_name/user

Body(Json)
{
	"name": "",
	"weixinid": "",
	"department": ""
}

#: Name = 显示的名字
#: weixinid = 微信号,请于微信应用内查看
#: department = 部门, 可通过部门列表的接口查看
```

### 更新用户
#### 一般来讲我们会更新用户的部门, 以让他可以在接收消息时更灵活, 这里使用的是数组哦
```
Post: http://coreos.me/api/$app_name/user

Response(Json)
{
	"name": "测试账号",
	"weixinid": "touzhijiagg",
	"department": [1, 2]
}
```

### 删除用户
#### 传递`weixinid` 直接删除

```
Delete: http://coreos.me/api/$app_name/user

Body(Json)
{
	"weixinid": "touzhijiagg"
}
```

#### 获取用户列表
```
Get: http://coreos.me/api/$app_name/user
```



## 部门管理

### 获取部门列表
#### 这块的接口可能会随着使用需求去扩展, 暂时就一个get方法
```
Get: http://coreos.me/api/group
```



## 发送消息
#### 没什么好解释的

```
Put: http://coreos.me/api/$app_name/send

{
	"touser": "itchenyi",
	"toparty": "3",
	"text": "Test",
	"source": "deploy system"
}

#: touser = 以unix 管道 ( | ) 来分隔用户名(`weixinid`), 对一个用户发送时不可加该符号
#: toparty = 部门ID, 向该部门全部用户推送消息, 可不填写该参数
#: text = 文本内容, 既用户最终收到的消息
#: source = 必填该参数, 以让用户可知道自己被什么系统通知了
```


