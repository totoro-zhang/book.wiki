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
     
     文件共享：父子进程共享一个文件表项
     在fork之后处理文件描述符两种常见情况：
     1：父进程等待子进程完成，无需对其描述符做任何处理
     2：父子进程各自执行不同的程序段。在这种情况下，fork之后，父子进程各自关闭他们不需要使用的
        文件描述符

     父子进程之间的区别是：
     .fork的返回值
     .进程ID不同
     .两个进程的具有不同的父进程ID
     .子进程的tms_utime 、tms_stime、tms_cutime以及tms_ustime值均被设置为0
     .父进程设置的文件锁不会被子进程继承
     .子进程的未处理的闹钟（alarm）被清除
     .子进程未处理的信号集设置为空集
### 涉及函数
     头文件：#include<unistd.h>
     函数：
     pid_t fork(void);     返回值：子进程中返回0，父进程中返回子进程的ID，出错返回-1
## wait和waitpid函数
### 调用wait和waitpid的进程可能会发生什么情况：
    .如果其所有子进程都还在运行，则阻塞
    .如果一个子进程已经终止，正等待父进程获取其终止状态，则取得该子进程的终止状态立即返回
    .如果它没有任何子进程则立即出错返回。
### 涉及函数
     头文件：#include<sys/wait.h>
     函数：
     paid_t wait(int *statloc);
     paid_t waitpid(pid_t pid,int *statloc,int options);
     两个函数的返回值：若成功则返回进程ID，0，若出错返回-1
## note
     试验中发现，如果仅仅是除0，进程并没有退出，如果除0再赋值就会退出。