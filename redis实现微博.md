## 表设计
用户表设计
```php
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
```php
1. 获取用户表单上传的用户名和密码
2. redis->get("user:username:$username:userid")   //判断用户名是否已经存在，存在则报错
3. userid=redis->do(incr globalUserId)  //新增用户，并将最新值最为用户id
4. redis->set("user:userid:$userid:username", $username)  //userid->username
5. redis->set("user:username:$username:password", $password)  //username->password
6. redis->set("user:username:$username:userid", $userid)   //username->userid
```
## 用户登录
```php
1. 获取用户表单上传的用户名和密码
2. redis->get("user:username:$username:userid")  //获取用户id,检测用户是否存在
3. redis->get("user:username:$username:password")  //检测用户密码是否正确。
```

## 粉丝关系
```php
用集合存储
redis->set("$userid:following", $star) //将star添加到userid的关注列表中 
redis->set("$star:followers", $userid) //将userid添加到star的粉丝列表中

redis->scard("$userid:following")  //获取用户userid的关注人数
redis->scard("$userid:followers")  //获取用户userid的粉丝人数
```
## 微博发布与推送
```php
发布
$postid = redis->incr("global:postid")  //微博唯一id
redis->set("post:$postid:userid", $userid) //发布微博的作者
redis->set("post:$postid:posttime", time.Time())  //发布时间
redis->set("post:$postid:content", $content) //存储微博内容

推送
$fans = redis->smembers("$userid:followers")  //获取用户粉丝列表
$fans[]=$userid    //发布的微博也要推送给自己
foreach( $fans as $fanid)  {
     redis->lpush("receivepost:$fanid", $postid)  //将微博id推送到粉丝微博列表
}
```

## 最新注册用户显示(或最新微博展示)
```php
注册用户userid后
redis->lpush("newuserlink", $userid)  //从列表头部插入
redis->ltrim("newuserlink", 0，49)  //取最新注册的50个用户
```

## 用户登录自动跳转
```php
检测到用户登录状态后，自动跳转到主页
用户第一次登录后，通过
setcookie("username", $username) 设置cookie
用户之后的请求中，都将在http请求头中携带username字段
服务端再解析出相应的头:
$_COOKIE["username"] 如果读取到则进行跳转。
```

## 加强cookie安全
```php
攻击者可以通过伪造cooike来访问其他人的记录
我们在第一次用户登录时，cookie中再添加一个随机数，并写入redis，之后用户每次访问时再判断传来的cookie是否与
redis中的一致
function islogin() {
    $secret = redis->get("user:userid".$_COOKIE["userid"],":authsecret");
    if ($_COOKIE["secret"] != $secret) {
        return false
    }
}
```

## 用哈希数据存储微博
```php
$r->hmset("post:postid".$postid, array('userid' => $userid, 'time' => time(), 'content' => $content))
```

## 关系数据库和非关系数据库的转换
关系数据库
user表

|  表名 | user |  |
| ------ | ------ | ------ |
|  userid | username | password |
| 1 | lihong | 12345 |

非关系数据库

|  key前缀 | user |  |
| ------ | ------ | ------ |
|  user:userid | user:userid:$userid:username | user:userid:$userid:password |
| 1 | lihong | 12345 |

## 粉丝拉取模式
背景：原有的推送模式，明星每发送微博就push到粉丝的列表中，很可能粉丝很久没登录或者根本不想看那么多的微博，造成浪费，所以我们改成粉丝pull模式。
```php
lastpull = redis->get('lastpull:userid'.$userid) //获取用户最后收到的微博id
$latest = array()
foreach($star as $s) {
    $latest = array_merge($latest, $redis->zrangebyscore("starpost:userid:".$s, $lastpull + 1, 1<<32-1))  //
    //获取当前用户关注但还未订阅的微博
}
sort($latest);  //明星之间不是按时间严格的，所以需要重新排序
forecach($latest as $l)  {
       redis->lpush("receivepost".$userid, $l)
} 
redis->ltrim("receivepost".$userid, 0, 999)  //取最新的1000条。
``` 