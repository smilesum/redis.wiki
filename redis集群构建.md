```c++
typedef struct clusterNode {
    mstime_t ctime; /* 节点创建时间 */
    char name[REDIS_CLUSTER_NAMELEN]; /* Node name, hex string, sha1-size */
    int flags;      /* REDIS_NODE_... */
    uint64_t configEpoch; /* Last configEpoch observed for this node */
    unsigned char slots[REDIS_CLUSTER_SLOTS/8]; /* 节点处理槽标志，是个Bitmap,为1的位代表正被该槽处理 */
    int numslots;   /* 当前节点处理的槽数 */
    int numslaves;  /* 从节点数量 */
    struct clusterNode **slaves; /* 从节点指针 */
    struct clusterNode *slaveof; /* 指向master节点 */
    mstime_t ping_sent;      /* Unix time we sent latest ping */
    mstime_t pong_received;  /* Unix time we received the pong */
    mstime_t fail_time;      /* Unix time when FAIL flag was set */
    mstime_t voted_time;     /* Last time we voted for a slave of this master */
    mstime_t repl_offset_time;  /* Unix time we received offset for this node */
    mstime_t orphaned_time;     /* Starting time of orphaned master condition */
    long long repl_offset;      /* Last known repl offset for this node. */
    char ip[REDIS_IP_STR_LEN];  /* Latest known IP address of this node */
    int port;                   /* Latest known port of this node */
    clusterLink *link;          /* TCP/IP link with this node */
    list *fail_reports;         /* List of nodes signaling this as failing */ //通告该节点下线的节点
} clusterNode;
```