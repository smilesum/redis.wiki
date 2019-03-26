## 动态字符串sds
sds中保存有长度信息，这样当sds将free用完时，可以根据保存的len信息将长度扩至两倍
```c++
struct sdshdr {
    unsigned int len;  //已经使用的长度
    unsigned int free; //未使用的长度
    char buf[];        //实际存放的数据
};
```

## 双端链表adlist
```c++
typedef struct list {
    listNode *head;            //链表头
    listNode *tail;            //链表尾
    void *(*dup)(void *ptr);  //复制节点时调用的函数
    void (*free)(void *ptr);  //释放节点时调用的函数
    int (*match)(void *ptr, void *key);  //判断当前的节点与key是否一致，在查找指定key时使用
    unsigned long len;        //链表长度
} list;

typedef struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
} listNode;
```