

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
      
 To set the password for Singleuser 
            modeModify the /etc/sysconfig/init from  "/sbin/sushell" to "/sbin/sulogin"
 To Set the password for grub.
        Set the password for grub by using below command

<img width="311" alt="image" src="https://user-images.githubusercontent.com/34210666/236519430-11dfd9e5-aff0-4f88-9cc0-7455f697c554.png">
       We can see the encrypted password in    "# cat /boot/grub2/user.cfg"

       To update the grub password to kernel need to execute below command
       " grub2-mkconfig -o /boot/grub2/grub.cfg"  

4) PAM policies
   
5) Vulnerabilities checkup     ---OS related 
       
#yum cheklist or #yum update --security    We can see what the security patches are available. 

6) Permit root login -- Disable
    We have to disable the root login access for security purpose.
   
    <img width="425" alt="image" src="https://user-images.githubusercontent.com/34210666/236521482-addc8d0f-3c82-4e80-a210-bdc2d086f879.png"> 
 
We need to change the permit root login "yes to no"

7) Unwanted services disable

 Based on the requirement we need to disable service by using 
     
           " # systemctl disable service name"

   <img width="530" alt="image" src="https://user-images.githubusercontent.com/34210666/236522008-b66fedf7-2167-4b8d-9325-a3f8a3ffba7c.png">


8)Disable ctl+alt+del functions

 To Disable the ctl+alt+del function by using below command 

<img width="472" alt="image" src="https://user-images.githubusercontent.com/34210666/236523310-1876ac86-a079-43c5-a506-f199e4a50e5d.png">

9)Set the log rotate
  
 https://linuxconfig.org/setting-up-logrotate-on-redhat-linux#:~:text=Testing%20a%20new%20Logrotate%20configuration%201%20Create%20some,was%20rotated%20and%20new%20log%20file%20was%20created. 


iii) What is the KDUMP

kdump is a service which provides a crash dumping mechanism. The service enables you to save the contents of the system memory for analysis.

iv) Patching Activity
Pre-requisite:

Ensure whether the back is available or not.

Take the artifacts ( Pre-checks like "#df -h ,#date ,# cat /etc/fstab , #uptime , #ifconfig -a and  etc...)

We need to inform to app and db team to stop the db and app. once we get the confirmation from app and db then we can proceed with patching activity.

Perform the patching:

Manual -- 

         #yum update -y or yum update --secuirty

Tools -- Based on the environment the can use some tools for patching like RPC (Real patching continuous), Bigfix , System manager (AWS service   and Ansible( We need to create the playbook for patch and run it ).

RPC : 
We need to add the servers name in the activity and schedule it as per patching schedule time and Execute the activity.

Note: If we want to exclude the packages like java or python (application related because we could face compatible issues), we need to add it in the exclude option.


There we can see the completion or failed patching status with server names. We have to login to the server and run it manually.

 iv.i) How to roleback patching activity

 Login to the server and check the last updated packages by using " yum history" Here we can see the output like below mentioned.

<img width="533" alt="image" src="https://user-images.githubusercontent.com/34210666/236527818-f1e48d2f-e0fe-4af4-be38-79f547021d51.png">

 
Run the below command to role it back 

        #yum history undo ID

 iv.ii) Kernel panic error.

        Most of the time we can get the kernel panic because of package not installed properly or cause of hard disk.
 
 Boot the server into old kernel and undo the last changes and re-patch.

How to know the disk error occur

We have to login to anaconda shell and then execute the "dmesg -T ". There we can see the hardware related logs.


 iv.iii) What we do when we get dracut:/# on screen

Dracut mode we can it when initramfs related file got corrupted or deleted.

Here we have to take the server into rescue mode and resintall it by using below command.

     #dracut -f /boot/initramfs-3.10.0-693.el7.x86_64.img $(uname -r)

Reboot the system

 iv.iv) What we do when we grub rescue> screen
 
Here we have to take the server into rescue mode and resintall it by using below command

    # grub-install -root-directory=/mnt/ /dev/sda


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
