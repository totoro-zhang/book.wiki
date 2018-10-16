# 进程控制
## 1.进程标识符
### 知识点：
     每个进程都有一个非负整型标示的唯一进程ID
### 涉及函数：
    头文件：#include<unistd.h>
    函数：
    pid_t getpid(void);    返回值：调用进程的进程ID
    pid_t getppid(void);   返回值：调用进程的父进程ID
    uid_t getuid(void);    返回值：调用进程的实际用户ID
    uid_t geteuid(void);   返回值：调用进程的有效用户ID
    gid_t getgid(void);    返回值：调用进程的实际组ID
    gid_t getegid(void);   返回值：调用进程的有效组ID
## 2.fork函数 
### 知识点：
     fork函数被调用一次，但返回两次。两次返回的唯一区别是子进程的返回值是0,
     而父进程的返回值则是子进程的进程ID。
     在fork之后是父进程先执行还是子进程先执行是不确定的。

     strlen计算不包含终止null字节的字符串长度，而sizeof则计算包括终止null字节的缓冲区长度。
     两者之间的另一个差别是，使用strlen需进行一次函数调用，而对于sizeof而言，因为缓冲区已经
     用已知的字符串进行了初始化，其长度是固定的，所以sizeof在编译时计算缓冲区长度
### 涉及函数
     头文件：#include<unistd.h>
     函数：
     pid_t fork(void);     返回值：子进程中返回0，父进程中返回子进程的ID，出错返回-1