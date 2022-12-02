UID        PID  PPID  C STIME TTY          TIME CMD
UserName+  5590  5377 99 16:37 pts/2    00:35:03 lotus daemon
UserName+  6435  5423 99 16:40 pts/8    00:35:21 lotus-miner run

Run the following command with your Lotus PPID value: cat /proc/5377/limits. This will output a screen that looks like this:
Limit                     Soft Limit           Hard Limit           Units     
Max cpu time              unlimited            unlimited            seconds   
Max file size             unlimited            unlimited            bytes     
Max data size             unlimited            unlimited            bytes     
Max stack size            8388608              unlimited            bytes     
Max core file size        0                    unlimited            bytes     
Max resident set          unlimited            unlimited            bytes     
Max processes             2063251              2063251              processes 
Max open files            1024                 1048576              files     
Max locked memory         16777216             16777216             bytes     
Max address space         unlimited            unlimited            bytes     
Max file locks            unlimited            unlimited            locks     
Max pending signals       2063251              2063251              signals   
Max msgqueue size         819200               819200               bytes     
Max nice priority         0                    0                    
Max realtime priority     0                    0                    
Max realtime timeout      unlimited            unlimited            us

PERMANENTLY SETTING YOUR LOTUS MAX OPEN FILES SETTING TO A NEW VALUE
Run the following command: sudo nano /etc/sysctl.conf
Add the following line to the opened file: fs.file-max = 1048576
Then run the following command to apply the above changes: sudo sysctl -p
Reboot your system and check your new limits have been applied using the same steps above.


fs.nr_open is worth considering too for /etc/sysctl.conf

setting the values in /etc/sysctl.conf is the only way to make the file limit work correctly with systemd controlled processes!

use ps ax | grep lotus to find the process id of a running lotus/lotus-miner/lotus-worker and then use cat /proc/PROCESS_ID/limits to evaluate that the limits set in the service file via LimitNOFILE=32000000:128000000 are working!


cat /etc/security/limits.conf
1. *               hard    nofile          1048576
1. *               soft    nofile          1048576
1. root            hard    nofile          1048576
1. root            soft    nofile          1048576

ulimit -SHn 1048576