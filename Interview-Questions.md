

i) House keeping alerts:
1) Filesystems space issues
   Ans:) i) First we need to get verify which files or directories utilizing the more space("#du -sh |  grep G" , if those are apps or db we need to check with them and based on their response we can move further.
         ii) archive(zip ,gzip and tar )
		  ZIP: To archive "#zip dest source" To Extract the zip file "#unzip zipfile"  -- We can do on files and dir
		  TAR: To archive the dir/file "#tar -cvzf 
		  gzip:Only for files
		  To delete the files or directories 
		  # rm -rf dir/file
		  
2) CPU high utilization
3) Memory high utilization

ii) Server Hardening Tasks:

1) Banner setup
2) MOTD(Message of the day)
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
