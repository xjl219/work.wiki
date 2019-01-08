[Android 命令（逆向）](https://github.com/xjl219/work/wiki/android-%E5%91%BD%E4%BB%A4)

[工作相关](https://github.com/xjl219/work/wiki/%E5%B7%A5%E4%BD%9C%E7%9B%B8%E5%85%B3)

android jni debug

export LD_LIBRARY_PATH=/data/local/
dalvikvm -verbose:jni -cp classes.dex:classes2.dex:classes3.dex:classes4.dex:classes5.dex:classes6.dex:classes7.dex:classes8.dex:classes9.dex:Hello.dex Hello   123

dalvikvm -cp classes.dex:classes2.dex:classes3.dex:classes4.dex:classes5.dex:classes6.dex:classes7.dex:classes8.dex:classes9.dex:Hello.dex Hello   123
单步步入（F7）  遇到函数，将进入函数代码内部
单步步过（F8）  执行下一条指令
运行到光标处（F4）   
断点（F2）  可以通过 [Debugger]-[Breakpoints]-[Breakpoint list] 查看断点，右键 [Edit] 可以设置断点
继续运行（F9）   
终止（CTRL-F2） 终止一个正在运行的调试进程
运行至返回（CTRL-F7）  一直在函数代码内部运行，直到遇到RETN（或断点）时才停止.
NOP指令是00  00  a0  e1 


adb shell am start -D -n com.greenpoint.android.mc10086.activity/com.leadeon.cmcc.base.StartPageActivity

adb forward tcp:23946 tcp:23946

jdb -connect com.sun.jdi.SocketAttach:hostname=127.0.0.1,port=8629



jdb -connect com.sun.jdi.SocketAttach:hostname=127.0.0.1,port=8700

