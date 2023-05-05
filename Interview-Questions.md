

 i) Housekeeping alerts:
1) Filesystems space issues

   Ans:) i) First we need to get verify which files or directories utilizing the more space    
               
        ("#du -sh |  grep G" , if those are apps or db we need to check with respective team and based on their response we can move further.
       
     ii) archive(zip ,gzip and tar )

		  ZIP: To archive "#zip dest source" To Extract the zip file "#unzip zipfile"  -- We can do on files and dir

		  TAR: To archive the dir/file "#tar -cvzf file.tar.gz file/dir (tar+gzip)"    -- We can do on files and dir

		  gzip:	gzip sourcename  -- it will create the file and delete the source 	-- Only on files
		  To delete the files or directories 
		  # rm -rf dir/file
		  iii) Deleted processes are using the high space  "#lsof | egrep "deleted|COMMAND or ps -ef |grep -i deleted " Then we have to kill the those proceses.
<img width="723" alt="image" src="https://user-images.githubusercontent.com/34210666/236284470-7f744eb8-0fa7-4d10-8466-3d72dc2e50e4.png">
 
2) CPU high utilization
   
We need to check the load average "uptime or top"

<img width="527" alt="image" src="https://user-images.githubusercontent.com/34210666/236284570-4d896f72-12ab-4a05-ac61-4d6db9aebf47.png">
 
   Check the process which are utilizing the high cpu: If those processes are related apps or db then inform to respective team

   To know the average of cpu utilization "# sar -u"

<img width="616" alt="image" src="https://user-images.githubusercontent.com/34210666/236284988-47b80630-12a9-4ccb-af48-975c747630be.png">

3) Memory high utilization
   We need to check the load average "uptime or top"

   Check the process which are utilizing the high Memory: If those processes are related apps or db then inform to respective team.
   We need to check the memory size "free -g"
 
<img width="484" alt="image" src="https://user-images.githubusercontent.com/34210666/236285303-6cc50a91-8d90-42aa-ac73-ba6ecb812302.png">

   If incase buffer is using the high memory then we can clean it with help of team

   #sync; echo 1 > /proc/sys/vm/drop_caches

   #sync; echo 2 > /proc/sys/vm/drop_caches

   #sync; echo 3 > /proc/sys/vm/drop_caches
   
ii) Server Hardening Tasks:

1) Banner setup

      Log in to remote Linux and Unix server.

      Edit the "/etc/ssh/sshd_config" file.

      Add/edit config option. For example: Banner /etc/ssh/my_banner
      
<img width="371" alt="image" src="https://user-images.githubusercontent.com/34210666/236399053-2e67fdb3-3aed-47ce-8119-c21d4ade02f4.png">

      Make sure you create a new file called /etc/ssh/my_banner file.
      Restart the sshd. systemctl restart sshd.service
<img width="319" alt="image" src="https://user-images.githubusercontent.com/34210666/236399218-c4de60a5-16e9-4469-a0e6-5bde037876f8.png">

2) MOTD (Message of the day):
   This is for to convey the activities of the systems like reboot or patching or it going to down like this.
   We need to add the message in /etc/motd file
   All users can see that msg when he login through ssh like.
 
<img width="482" alt="image" src="https://user-images.githubusercontent.com/34210666/236400344-c3c3690d-3c96-4be1-a844-820708ab01b2.png">

3) Set the password for single user mode and grub

4) PAM policies
5) Vulneribilies check up
6) Permit root login -- Disable
7) Unwanted services disable
8)Discable ctl+alt+del functions
9)Set the log rotate

iii) What is the KDUMP

iv) Patching Activity
 iv.i) How to role back patching actrivity
 iv.ii) Kernel panic error
 iv.iii) What we do when we get dracut:/# on screen
 iv.iv) What we do when we grub rescue> screen
 
v) Showing 90% disk utilization but when we see in that filesystem(/u01) it is showing empty only.
 
vi) how to create a user and that should be ask reset the password at first login.

vii) LVM extention, reduce and creation 

viii)Multipathing 

ix) How to mount the filesystem using the LUN.

x)Unable to access the host through ssh.

xi) Integrate the LDAP and DNS

xii) Getting access timedout while connecting to the host through ssh.

xiii) Host is hung/not responding

xiv)password less authentication

xv) NFS configuration & diff b/w nfs3 and nfs4 version

xvi) What is handshake 

xvii)Server build

xviii) How to take the clone and snapshot in vcentre

xix) What is the diff b/w clone and snapshot

xx) usermanagement

xxi) Performanc tunning (top,sar, vmstat and iostat)

xxii) Subcribe the host to redhat portal

xxiii) How to copy the file with timestamp

xxiv) How to scan the new disk in the system.
