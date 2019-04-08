```redis
setbit key_name 10086 1 //将key_name的第10086位置1
getbit key_name 10086   //获取key_name的第10086位

bitop AND\OR\XOR  destkey key1  key2  key3...  //将key1 key2  key3..可以的与、或、异或结果保存到destkey
bitop NOT destkey key1  //对key1求非操作，保存到destkey
```
## 统计连续登陆用户
http://www.zrray.com/art/209