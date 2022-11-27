* ll /usr/lib/x86_64-linux-gnu/libhwloc.so
* lrwxrwxrwx 1 root root 18 Mar  3  2020 /usr/lib/x86_64-linux-gnu/libhwloc.so -> libhwloc.so.15.1.0

* ll /usr/lib/x86_64-linux-gnu/libhwloc.so.5
* ls: cannot access '/usr/lib/x86_64-linux-gnu/libhwloc.so.5': No such file or directory

* ll /usr/lib/x86_64-linux-gnu/libhwloc.so.15.1.0 
* -rw-r--r-- 1 root root 327088 Mar  3  2020 /usr/lib/x86_64-linux-gnu/libhwloc.so.15.1.0

* excute
* ln -s /usr/lib/x86_64-linux-gnu/libhwloc.so.15.1.0 /usr/lib/x86_64-linux-gnu/libhwloc.so.5