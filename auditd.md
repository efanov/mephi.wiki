$ id
uid=1001(user1) gid=1001(user1) groups=1001(user1) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[user1@localhost ~]$ pwd
/home/user1
[user1@localhost ~]$ touch file1

# auditctl -D
No rules
[root@localhost Work]# auditctl -w /home/user1/file1  -p war -k user1_file1
[root@localhost Work]# auditctl -l
-w /home/user1/file1 -p rwa -k user1_file1


$ echo 'Hello, world!' > file1 
[user1@localhost ~]$ cat file1 
Hello, world!
[user1@localhost ~]$ chmod 600 file1 


# aureport 

Summary Report
======================
Range of time in logs: 01/01/1970 03:00:00.000 - 04/21/2020 02:30:36.143
Selected time for report: 01/01/1970 03:00:00 - 04/21/2020 02:30:36.143
Number of changes in configuration: 2052
Number of changes to accounts, groups, or roles: 14
Number of logins: 18
Number of failed logins: 10
Number of authentications: 80
Number of failed authentications: 10
Number of users: 5
Number of terminals: 9
Number of host names: 3
Number of executables: 65
Number of commands: 351
Number of files: 11731
Number of AVC's: 73
Number of MAC events: 104
Number of failed syscalls: 115
Number of anomaly events: 1
Number of responses to anomaly events: 0
Number of crypto events: 0
Number of integrity events: 0
Number of virt events: 0
Number of keys: 13
Number of process IDs: 533
Number of events: 18527

# aureport --auth -ts recent

Authentication Report
============================================
# date time acct host term exe success event
============================================
1. 04/21/2020 02:28:45 user1 localhost.localdomain pts/0 /usr/bin/su yes 1793
2. 04/21/2020 02:36:14 user1 localhost.localdomain tty3 /usr/bin/login yes 1812



# aureport --user -ts recent -i

User ID Report
====================================
# date time auid term host exe event
====================================
1. 04/21/2020 02:30:01 defanov pts0 ? /usr/bin/chmod 1802
2. 04/21/2020 02:30:03 defanov pts0 ? /usr/bin/ls 1803
3. 04/21/2020 02:30:03 defanov pts0 ? /usr/bin/ls 1804
4. 04/21/2020 02:30:03 defanov pts0 ? /usr/bin/ls 1805
5. 04/21/2020 02:30:08 unset (none) ? /usr/sbin/chronyd 1806
6. 04/21/2020 02:30:08 unset (none) ? /usr/sbin/chronyd 1807
7. 04/21/2020 02:30:36 defanov pts/0 localhost.localdomain /usr/bin/su 1808
8. 04/21/2020 02:30:36 defanov pts/0 localhost.localdomain /usr/bin/su 1809
9. 04/21/2020 02:36:02 unset ? ? /usr/lib/systemd/systemd 1810
10. 04/21/2020 02:36:09 unset ? ? /usr/lib/systemd/systemd 1811
11. 04/21/2020 02:36:14 unset tty3 localhost.localdomain /usr/bin/login 1812
12. 04/21/2020 02:36:14 unset tty3 localhost.localdomain /usr/bin/login 1813
13. 04/21/2020 02:36:14 unset tty3 localhost.localdomain /usr/bin/login 1814
14. 04/21/2020 02:36:14 user1 ? ? ? 1815
15. 04/21/2020 02:36:14 user1 tty3 ? /usr/bin/login 1815
16. 04/21/2020 02:36:14 user1 tty3 localhost.localdomain /usr/bin/login 1816
17. 04/21/2020 02:36:14 unset ? ? /usr/lib/systemd/systemd 1817
18. 04/21/2020 02:36:14 unset ? ? /usr/lib/systemd/systemd 1818
19. 04/21/2020 02:36:15 unset ? ? /usr/lib/systemd/systemd 1819
20. 04/21/2020 02:36:15 user1 ? ? ? 1820
21. 04/21/2020 02:36:15 user1 (none) ? /usr/lib/systemd/systemd 1820
22. 04/21/2020 02:36:15 user1 ? ? /usr/lib/systemd/systemd 1821
23. 04/21/2020 02:36:15 unset ? ? /usr/lib/systemd/systemd 1822
24. 04/21/2020 02:36:15 user1 tty3 localhost.localdomain /usr/bin/login 1823
25. 04/21/2020 02:36:15 user1 tty3 localhost.localdomain /usr/bin/login 1824
26. 04/21/2020 02:36:15 user1 tty3 localhost.localdomain /usr/bin/login 1825
27. 04/21/2020 02:36:18 user1 tty3 localhost.localdomain /usr/bin/login 1826
28. 04/21/2020 02:36:18 user1 tty3 localhost.localdomain /usr/bin/login 1827


# aureport --file -ts today -i

File Report
===============================================
# date time file syscall success exe auid event
===============================================
...
1371. 04/21/2020 02:29:30 file1 openat yes /usr/bin/cat defanov 1798
1372. 04/21/2020 02:29:38 file1 getxattr no /usr/bin/ls defanov 1799
1373. 04/21/2020 02:29:38 file1 lgetxattr yes /usr/bin/ls defanov 1800
1374. 04/21/2020 02:29:38 file1 getxattr no /usr/bin/ls defanov 1801
1375. 04/21/2020 02:30:01 file1 fchmodat yes /usr/bin/chmod defanov 1802
1376. 04/21/2020 02:30:03 file1 getxattr no /usr/bin/ls defanov 1803
1377. 04/21/2020 02:30:03 file1 lgetxattr yes /usr/bin/ls defanov 1804
1378. 04/21/2020 02:30:03 file1 getxattr no /usr/bin/ls defanov 1805


# aureport --file -ts today -i --summary

File Summary Report
===========================
total  file
===========================
...
9  file1


# ausearch --uid 1001 -ts recent
----
time->Tue Apr 21 03:02:58 2020
type=PROCTITLE msg=audit(1587427378.142:1847): proctitle=63686D6F64003630300066696C6531
type=PATH msg=audit(1587427378.142:1847): item=0 name="file1" inode=413903 dev=08:02 mode=0100660 ouid=1001 ogid=1001 rdev=00:00 obj=unconfined_u:object_r:user_home_t:s0 nametype=NORMAL cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1587427378.142:1847): cwd="/home/user1"
type=SYSCALL msg=audit(1587427378.142:1847): arch=c000003e syscall=268 success=yes exit=0 a0=ffffff9c a1=56297e2b8500 a2=180 a3=fff items=1 ppid=5171 pid=5227 auid=1000 uid=1001 gid=1001 euid=1001 suid=1001 fsuid=1001 egid=1001 sgid=1001 fsgid=1001 tty=pts0 ses=3 comm="chmod" exe="/usr/bin/chmod" subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 key="user1_file1"


# aureport --file -ts recent

File Report
===============================================
# date time file syscall success exe auid event
===============================================
1. 04/21/2020 03:02:58 file1 268 yes /usr/bin/chmod 1000 1847
[root@localhost Work]# 
[root@localhost Work]# 
[root@localhost Work]# 
[root@localhost Work]# 
[root@localhost Work]# ausearch -a 1847
----
time->Tue Apr 21 03:02:58 2020
type=PROCTITLE msg=audit(1587427378.142:1847): proctitle=63686D6F64003630300066696C6531
type=PATH msg=audit(1587427378.142:1847): item=0 name="file1" inode=413903 dev=08:02 mode=0100660 ouid=1001 ogid=1001 rdev=00:00 obj=unconfined_u:object_r:user_home_t:s0 nametype=NORMAL cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1587427378.142:1847): cwd="/home/user1"
type=SYSCALL msg=audit(1587427378.142:1847): arch=c000003e syscall=268 success=yes exit=0 a0=ffffff9c a1=56297e2b8500 a2=180 a3=fff items=1 ppid=5171 pid=5227 auid=1000 uid=1001 gid=1001 euid=1001 suid=1001 fsuid=1001 egid=1001 sgid=1001 fsgid=1001 tty=pts0 ses=3 comm="chmod" exe="/usr/bin/chmod" subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 key="user1_file1"




