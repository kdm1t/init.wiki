### 01. Write a script which displays only the login, UID and Path of each entry of the /etc/passwd file.

> #!/bin/bash  
> cat /etc/passwd | awk -F ":" '{print "Login:"$1 " UID:"$3 " Path:"$7}'  

Be sure to make your file executable! Use `chmod +X <filename>`.

### 02. Write a script which delete an ACTIVE user on the VM.
> #!/bin/bash  
> echo "Enter user to be deleted:"  
> read USER  
> pgrep -u $USER | while read PID; do sudo kill -9 $PID; done  
> echo "All $USER proccesses were killed"  
> sudo deluser $USER  
> echo "User $USER has been deleted."  

### 03.Three’s a Charm. Write a script of you choice
I created a [simple script](https://github.com/kdm1t/init/blob/master/scripts/03) for archiving and unzipping, I needed something like this, so as not to find the flags every time. 