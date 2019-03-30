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
typedef struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
} listNode;

typedef struct list {
    listNode *head;            //链表头
    listNode *tail;            //链表尾
    void *(*dup)(void *ptr);  //复制节点时调用的函数
    void (*free)(void *ptr);  //释放节点时调用的函数
    int (*match)(void *ptr, void *key);  //判断当前的节点与key是否一致，在查找指定key时使用
    unsigned long len;        //链表长度
} list;
```

## 字典
```c++
//哈希槽的实现
typedef struct dictEntry {
    void *key;              //槽的key
    union {                 //槽的val
        void *val;
        uint64_t u64;
        int64_t s64;
        double d;
    } v;
    struct dictEntry *next;  //指向下个槽
} dictEntry;

//字典属性设置
typedef struct dictType {
    unsigned int (*hashFunction)(const void *key);       //产生key的哈希值的函数
    void *(*keyDup)(void *privdata, const void *key);    //字典添加指定key时调用
    void *(*valDup)(void *privdata, const void *obj);    //字典将指定槽的val设为obj时调用
    int (*keyCompare)(void *privdata, const void *key1, const void *key2);  //字典比较key1和key2是否相等时调用
    void (*keyDestructor)(void *privdata, void *key);     //字典释放key时调用
    void (*valDestructor)(void *privdata, void *obj);     //字典释放val时调用
} dictType;

//哈希表
typedef struct dictht {
    dictEntry **table;      //槽，每个槽是个链表
    unsigned long size;     //槽的个数
    unsigned long sizemask; //key计算出来的哈希值与该掩码运算下，取适当的值 
    unsigned long used;     //该哈希表已经装载的元素数量
} dictht;

typedef struct dict {
    dictType *type;
    void *privdata;      
    dictht ht[2];       //两个哈希表，一个old，一个new(正在rehash)
    long rehashidx;     // 如果没有rehash则  rehashidx == -1  否则代表已经rehash到的索引
    int iterators;     /* number of iterators currently running */
} dict;
```

## 整数集合
整数集合是有序集合，当新添加超出范围的数时进行整型提升。
```c++
typdef struct intset {
    uint32_t encoding;  //存储编码方式,int26,int32,int64
    uint32_t length;    //存储元素个数
    int8_t contents[];  //存储字节
} inttset;
```
## 跳跃表
```c++
typedef struct zskiplistNode {
    robj *obj;     //节点指向的对象
    double score;  //对象的优先级
    struct zskiplistNode *backward;     //每个节点指向的前一个节点，用于在删除节点时迅速获取尾节点
    struct zskiplistLevel {
        struct zskiplistNode *forward;  //每个节点该层指向的下一个节点
        unsigned int span;   //跨度，即到forward的距离差
    } level[];
} zskiplistNode;

typedef struct zskiplist {
    struct zskiplistNode *header, *tail;
    unsigned long length;   //跳跃表的节点数量
    int level;          //表中当前出现的最大层，不包括表头
} zskiplist;
```