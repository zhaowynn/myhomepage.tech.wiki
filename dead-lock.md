When debug program, found front-end web side was **blocked/freeze**. I think some problems happened in server side. 

After use "`sudo pstack PID`", found two threads were waiting for same locker, maybe **dead-lock** happened as following logs:

```c
[pcmddash@badash-linux-6 pcmd]$ sudo pstack 27087
Thread 7 (Thread 0x7fc85ae43700 (LWP 27092)):
#0  0x00007fc954a9642d in __lll_lock_wait () from /lib64/libpthread.so.0
#1  0x00007fc954a91dcb in _L_lock_812 () from /lib64/libpthread.so.0
#2  0x00007fc954a91c98 in pthread_mutex_lock () from /lib64/libpthread.so.0
#3  0x000000000040953a in update_rule (deleted_rule=std::vector of length 0, capacity 0) at aggregator.c:362
#4  0x0000000000409f46 in aggregator_main_loop () at aggregator.c:503
#5  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#6  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 6 (Thread 0x7fc85a642700 (LWP 27093)):
#0  0x00007fc954a9642d in __lll_lock_wait () from /lib64/libpthread.so.0
#1  0x00007fc954a91dcb in _L_lock_812 () from /lib64/libpthread.so.0
#2  0x00007fc954a91c98 in pthread_mutex_lock () from /lib64/libpthread.so.0
#3  0x000000000040953a in update_rule (deleted_rule=std::vector of length 0, capacity 0) at aggregator.c:362
#4  0x0000000000409a54 in update_rule_by_gw () at aggregator.c:398
#5  0x0000000000411321 in handle_update () at gateway.c:374
#6  0x00000000004115f9 in handle_request (script_name=0x7fc85400311c "/gateway/updateAlarm") at gateway.c:424
#7  0x0000000000411741 in fcgi_main_loop () at gateway.c:456
#8  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#9  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 5 (Thread 0x7fc859e41700 (LWP 27094)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2612948) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2612948) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 4 (Thread 0x7fc859640700 (LWP 27095)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2619e30) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2619e30) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 3 (Thread 0x7fc858e3f700 (LWP 27096)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2621318) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2621318) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 2 (Thread 0x7fc853fff700 (LWP 27097)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2628800) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2628800) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 1 (Thread 0x7fc954ea0840 (LWP 27087)):
#0  0x00007fc954a90f57 in pthread_join () from /lib64/libpthread.so.0
#1  0x0000000000405206 in Thread::join (this=0x2612948) at thread.h:31
#2  0x00000000004053e3 in ThreadCtrl::waitForEnd (this=0x2611bd0) at thread.h:74
#3  0x0000000000404ded in collector_start_multiple_thread (work_thread_num=4) at collector.c:131
#4  0x0000000000404f11 in collector_main_loop (work_thread_num=4) at collector.c:170
#5  0x00000000004047c2 in main (argc=5, argv=0x7ffe8ad41a48) at main.c:79

......

[pcmddash@badash-linux-6 pcmd]$ sudo pstack 27087
Thread 7 (Thread 0x7fc85ae43700 (LWP 27092)):
#0  0x00007fc954a9642d in __lll_lock_wait () from /lib64/libpthread.so.0
#1  0x00007fc954a91dcb in _L_lock_812 () from /lib64/libpthread.so.0
#2  0x00007fc954a91c98 in pthread_mutex_lock () from /lib64/libpthread.so.0
#3  0x000000000040953a in update_rule (deleted_rule=std::vector of length 0, capacity 0) at aggregator.c:362
#4  0x0000000000409f46 in aggregator_main_loop () at aggregator.c:503
#5  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#6  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 6 (Thread 0x7fc85a642700 (LWP 27093)):
#0  0x00007fc954a9642d in __lll_lock_wait () from /lib64/libpthread.so.0
#1  0x00007fc954a91dcb in _L_lock_812 () from /lib64/libpthread.so.0
#2  0x00007fc954a91c98 in pthread_mutex_lock () from /lib64/libpthread.so.0
#3  0x000000000040953a in update_rule (deleted_rule=std::vector of length 0, capacity 0) at aggregator.c:362
#4  0x0000000000409a54 in update_rule_by_gw () at aggregator.c:398
#5  0x0000000000411321 in handle_update () at gateway.c:374
#6  0x00000000004115f9 in handle_request (script_name=0x7fc85400311c "/gateway/updateAlarm") at gateway.c:424
#7  0x0000000000411741 in fcgi_main_loop () at gateway.c:456
#8  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#9  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 5 (Thread 0x7fc859e41700 (LWP 27094)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2612948) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2612948) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 4 (Thread 0x7fc859640700 (LWP 27095)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2619e30) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2619e30) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 3 (Thread 0x7fc858e3f700 (LWP 27096)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2621318) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2621318) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 2 (Thread 0x7fc853fff700 (LWP 27097)):
#0  0x00007fc954a96b03 in recvfrom () from /lib64/libpthread.so.0
#1  0x00000000004314cb in Thread::loop (this=0x2628800) at thread.c:167
#2  0x00000000004313ee in working_routine (data=0x2628800) at thread.c:133
#3  0x00007fc954a8fe25 in start_thread () from /lib64/libpthread.so.0
#4  0x00007fc952e1a34d in clone () from /lib64/libc.so.6
Thread 1 (Thread 0x7fc954ea0840 (LWP 27087)):
#0  0x00007fc954a90f57 in pthread_join () from /lib64/libpthread.so.0
#1  0x0000000000405206 in Thread::join (this=0x2612948) at thread.h:31
#2  0x00000000004053e3 in ThreadCtrl::waitForEnd (this=0x2611bd0) at thread.h:74
#3  0x0000000000404ded in collector_start_multiple_thread (work_thread_num=4) at collector.c:131
#4  0x0000000000404f11 in collector_main_loop (work_thread_num=4) at collector.c:170
#5  0x00000000004047c2 in main (argc=5, argv=0x7ffe8ad41a48) at main.c:79
```