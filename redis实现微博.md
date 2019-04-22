## 表设计
用户表设计
```java
全局变量: globalUsedId

用户表设计：
userid    用户唯一id，主键
username  用户名
password  用户密码
---
userid
用户的唯一主键，注册时通过
    incr userid
实现增加

redis->set("user:userid:$userid:username", $username)     //通过用户id获取用户名
redis->set("user:username:$username:password", $password) //通过用户名获取用户密码
redis->set("user:username:$username:userid", $userid)     //通过用户名获取用户id
```
## 用户注册
```java
1. 获取用户表单上传的用户名和密码
2. redis->get("user:username:$username:userid")   //判断用户名是否已经存在，存在则报错
3. userid=redis->do(incr globalUserId)  //新增用户，并将最新值最为用户id
4. redis->set("user:userid:$userid:username", $username)  //userid->username
5. redis->set("user:username:$username:password", $password)  //username->password
6. redis->set("user:username:$username:userid", $userid)   //username->userid
```
## 用户登录
```java
1. 获取用户表单上传的用户名和密码
2. redis->get("user:username:$username:userid")  //获取用户id,检测用户是否存在
3. redis->get("user:username:$username:password")  //检测用户密码是否正确。
```

## 粉丝关系
```java
```