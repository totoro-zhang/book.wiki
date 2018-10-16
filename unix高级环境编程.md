读书笔记
# 进程控制
## 进程标识符
### 每个进程都有一个非负整型标示的唯一进程ID
### 涉及函数：
    头文件：#include<unistd.h>
    函数：
    pid_t getpid(void);    返回值：调用进程的进程ID
    pid_t getppid(void);   返回值：调用进程的父进程ID
    uid_t getuid(void);    返回值：调用进程的实际用户ID
    uid_t geteuid(void);   返回值：调用进程的有效用户ID
    gid_t getgid(void);    返回值：调用进程的实际组ID
    gid_t getegid(void);   返回值：调用进程的有效组ID
     