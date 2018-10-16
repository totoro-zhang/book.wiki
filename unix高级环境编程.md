读书笔记
# 进程控制
## 进程标识符
### 每个进程都有一个非负整型标示的唯一进程ID
### 涉及函数：
    头文件：#include<unistd.h>
函数：pid_t getpid(void); 返回值：调用进程的进程ID
     pid_t getppid(void);返回值：调用进程的父进程ID
     