## Introduction

- **Goal:** To complete the Bandit CTF up to Level 33.
    
- **Resources Used:**
- GS: Introduction to CTFs: [https://help.hackthebox.eu/en/articles/5200851-gs-introduction-to-ctfs](https://help.hackthebox.eu/en/articles/5200851-gs-introduction-to-ctfs)
- [https://github.com/ctfs](https://github.com/ctfs)
- [https://github.com/apsdehal/awesome-ctf](https://github.com/apsdehal/awesome-ctf)
- Hack the Box: [https://www.hackthebox.eu/](https://www.hackthebox.eu/)
---

## Level 0 to Level 1

- **Objective:** The goal is to retrieve the password for the `bandit1` user.
- **Commands Used:**
    - `ssh bandit0@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cat readme`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls`.
    3. The file `readme` contains the password. Read its contents using `cat readme`.
- **Password:** ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913151456.png)
---

## Level 1 to Level 2

**Objective:** The goal is to retrieve the password for the `bandit2` user.
- **Commands Used:**
    - `ssh bandit1@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cat ~/-`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls` to view the filename.
    3. The file `-` contains the password. Read its contents using `cat ~/-`.Specifying full directory allowed me to view the dashed filename
- **Password:** 263JGJPfgU6LtdEvgfWU1XP5yac29mFx
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913152226.png)
---

## Level 2 to Level 3

**Objective:** The goal is to retrieve the password for the `bandit3` user.
- **Commands Used:**
    - `ssh bandit2@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cat '/home/bandit2/--spaces in this filename--'`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls` to view the filename.
    3. The file `--spaces in this filename--` contains the password. Read its contents using `cat '/home/bandit2/--spaces in this filename--'`. Specifying full directory allowed me to view the dashed filename with the use of quotes
- **Password:** MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913153133.png)

---

## Level 3 to Level 4

**Objective:** The goal is to retrieve the password for the `bandit4` user.
- **Commands Used:**
    - `ssh bandit3@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cd`
    - `cat '...Hiding-From-You'`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls -la` to view the filename. We used that because its a hidden file
    3. The file `...Hiding-From-You` contains the password. Read its contents using `cat '...Hiding-From-You'`. Specifying full directory allowed me to view the dashed filename with the use of quotes
- **Password:** 2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913153818.png)

---

## Level 4 to Level 5

**Objective:** The goal is to retrieve the password for the `bandit5` user.
- **Commands Used:**
    - `ssh bandit4@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cd`
    - `find -- *`
    - `cat ~/inhere/-file07`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls` to view the filename.
    3. There are many file names startig with dashed. To see which is human readable we used `file -- *`, this showed us the ASCII text.
    4. To view the password we used `cat ~/inhere/-file07`  within the inhere directory
- **Password:** 4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913160017.png)
---

## Level 5 to Level 6

**Objective:** The goal is to retrieve the password for the `bandit6` user.
- - **Commands Used:**
    - `ssh bandit5@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cd`
    - `find -type f -size 1033c ! -executable`
    - `cat maybehere07/.file2`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls` to view the filename.
    3. The directory /inhere contains other directories, to find the one which matches our properties we use the command `find -type f -size 1033c ! -executable`
    4. To view the password we used `cat maybehere07/.file2`  within the inhere directory
- **Password:** HWasnPhtq9AVKe0dmk45nxy20cvUa6EG
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913160810.png)
---
## Level 6 to Level 7

**Objective:** The goal is to retrieve the password for the `bandit7` user.
- - **Commands Used:**
    - `ssh bandit6@bandit.labs.overthewire.org -p 2220`
    - `find / -type f -user bandit7 -group bandit6 -size 33c`
    - `cat /var/lib/dpkg/info/bandit7.password`
- **Steps:**
    1. Connected to SSH using the data provided
    2. Ran the command `find / -type f -user bandit7 -group bandit6 -size 33c`
    3. The above command checked for every file in the root directory, we checked through the list and found the file name matching bandit7.password. That was our file name where the password was stored
    4. To view the password we used `cat /var/lib/dpkg/info/bandit7.password`.
- **Password:** morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913171652.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250913171749.png)

---

## Level 7 to Level 8

**Objective:** The goal is to retrieve the password for the `bandit8` user.
- - **Commands Used:**
    - `ssh bandit7@bandit.labs.overthewire.org -p 2220`
    - `grep -w "millionth" data.txt`
- **Steps:**
    1. Connected to SSH using the data provided
    2. Used the grep command but checked the man page first using `man grep` to see which option matches what i need to find
    3. The option we used was `-w`, this enabled us to extract the line containing millionth from the file `grep -w "millionth" data.txt`
- **Password:** dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913172411.png)

---

## Level 8 to Level 9

**Objective:** The goal is to retrieve the password for the `bandit9` user.
- - **Commands Used:**
    - `ssh bandit8@bandit.labs.overthewire.org -p 2220`
    - `cat data.txt | sort | uniq -u`
- **Steps:**
    1. Connected to SSH using the data provided
    2. The password only occurs once, for that we need to sort the data using `sort` and then we can use `uniq -u` this only prints lines which are unique that have appeared only once. We combines all the commands together using pipe `|`
    3. To view the password we used `cat data.txt | sort | uniq -u` 
- **Password:** 4CKMh1JI91bUIZZPXDqGanal4xvAg0JM
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913173201.png)

---

## Level 9 to Level 10

**Objective:** The goal is to retrieve the password for the `bandit10` user.
- - **Commands Used:**
    - `ssh bandit9@bandit.labs.overthewire.org -p 2220`
    - `strings data.txt | grep "===="`
- **Steps:**
    1. Connected to SSH using the data provided
    2. To view the password we used `strings data.txt | grep "======"`, we did this due to the description which stated the password has several `=` so we used grep to match anything that had several =
- **Password:** FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913215702.png)

---

## Level 10 to Level 11

**Objective:** The goal is to retrieve the password for the `bandit11` user.
- - **Commands Used:**
    - `ssh bandit10@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `base64 -d data.txt`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls` to view the filename.
    3. As stated the password is encoded in order to decode it we use the option `-d` with the base command so we used `base64 -d data.txt`, this decoded the encoded message.
- **Password:** dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913215956.png)

---

## Level 11 to Level 12

**Objective:** The goal is to retrieve the password for the `bandit12` user.
- - **Commands Used:**
    - `ssh bandit11@bandit.labs.overthewire.org -p 2220`
    - `cat data.txt`
    - `cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
- **Steps:**
    1. Connected to SSH using the data provided
    2. Viewed the content within the file first to see how it is
    3. Used this command `cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'` to fix it and see the password and text in a correct format. It replaces every letter with the letter 13 places ahead in alphabet.
- **Password:** 7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913220621.png)

---

## Level 12 to Level 13

**Objective:** The goal is to retrieve the password for the `bandit13` user.
- - **Commands Used:**
    - `ssh bandit12@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cd`
    - `xxd -r data.txt data.bin`
    - `cat data`
- **Steps:**
    1. Connected to SSH using the data provided
    2. Created a directory in /tmp as requested and continued with the process.
    3. Converted hexdump to binary using `xxd -r data.txt data.bin`
    4. We proceeded to identify what type of file this is by using `file data.bin`. It showed its a compressed file of gzip or bzip2 or tar
    5. We kept decompressing the file and kept checking what file type it is till we reached and saw it is ASCII text, then we proceeded using `cat` to view the password
- **Password:** FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913222931.png)

---

## Level 13 to Level 14

**Objective:** The goal is to retrieve the password for the `bandit14` user.
- - **Commands Used:**
    - `ssh bandit13@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `ssh -i sshkey.private bandit14@localhost -p 2220`
    - ` cat /etc/bandit_pass/bandit14`
- **Steps:**
    1. Connected to SSH using the data provided
    2. List the files in the current directory using `ls` to view the filename which was sshkey.private
    3. To login to user bandit14 using sshkey we use this command `ssh -i sshkey.private bandit14@localhost -p 2220`. Once logged in we can now view the password
    4. To view the password we used `cat /etc/bandit_pass/bandit14`. This showed us the password.
- **Password:** MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913223851.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250913223909.png)

---

## Level 14 to Level 15

**Objective:** The goal is to retrieve the password for the `bandit15` user.
- - **Commands Used:**
    - `ssh bandit14@bandit.labs.overthewire.org -p 2220`
    - `telnet localhost 30000`
- **Steps:**
    1. Connected to SSH using the data provided
    2. To get the next password we need to send current password to localhost 30000
    3. We used the command `telnet localhost 30000`, once in we pasted our current password and entered. This provided us with the next level password.
- **Password:** 8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913224425.png)

---
## Level 15 to Level 16

**Objective:** The goal is to retrieve the password for the `bandit16` user.
- - **Commands Used:**
    - `ssh bandit15@bandit.labs.overthewire.org -p 2220`
    - `man openssl`
    - `openssl s_client -connect localhost:30001
`
- **Steps:**
    1. Connected to SSH using the data provided
    2. To get the next password we need to send current password to localhost 30001 using SSL/TLS, checked manpage for openssl.
    3. We used the command `openssl s_client -connect localhost:30001`, once in we pasted our current password and entered. This provided us with the next level password.
- **Password:** kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913225407.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250913225423.png)
---

## Level 16 to Level 17

**Objective:** The goal is to retrieve the password for the `bandit17` user.
- - **Commands Used:**
    - `ssh bandit16@bandit.labs.overthewire.org -p 2220`
    - `nmap -sV -p 31000-32000 localhost`
    - `openssl s_client -connect localhost:31790 -quiet`
- **Steps:**
    1. Connected to SSH using the data provided
    2. To get the next password we need to send current password to localhost to a certain port with SSL/TLS.
    3. To identify the open ports in that range we used nmap command
    4. We used the command `openssl s_client -connect localhost:31790 -quiet`, once in we pasted our current password and entered. This provided us with the next level password. The password was Private key
- **Password:** -----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAvmOkuifmMg6HL2YPIOjon6iWfbp7c3jx34YkYWqUH57SUdyJ
imZzeyGC0gtZPGujUSxiJSWI/oTqexh+cAMTSMlOJf7+BrJObArnxd9Y7YT2bRPQ
Ja6Lzb558YW3FZl87ORiO+rW4LCDCNd2lUvLE/GL2GWyuKN0K5iCd5TbtJzEkQTu
DSt2mcNn4rhAL+JFr56o4T6z8WWAW18BR6yGrMq7Q/kALHYW3OekePQAzL0VUYbW
JGTi65CxbCnzc/w4+mqQyvmzpWtMAzJTzAzQxNbkR2MBGySxDLrjg0LWN6sK7wNX
x0YVztz/zbIkPjfkU1jHS+9EbVNj+D1XFOJuaQIDAQABAoIBABagpxpM1aoLWfvD
KHcj10nqcoBc4oE11aFYQwik7xfW+24pRNuDE6SFthOar69jp5RlLwD1NhPx3iBl
J9nOM8OJ0VToum43UOS8YxF8WwhXriYGnc1sskbwpXOUDc9uX4+UESzH22P29ovd
d8WErY0gPxun8pbJLmxkAtWNhpMvfe0050vk9TL5wqbu9AlbssgTcCXkMQnPw9nC
YNN6DDP2lbcBrvgT9YCNL6C+ZKufD52yOQ9qOkwFTEQpjtF4uNtJom+asvlpmS8A
vLY9r60wYSvmZhNqBUrj7lyCtXMIu1kkd4w7F77k+DjHoAXyxcUp1DGL51sOmama
+TOWWgECgYEA8JtPxP0GRJ+IQkX262jM3dEIkza8ky5moIwUqYdsx0NxHgRRhORT
8c8hAuRBb2G82so8vUHk/fur85OEfc9TncnCY2crpoqsghifKLxrLgtT+qDpfZnx
SatLdt8GfQ85yA7hnWWJ2MxF3NaeSDm75Lsm+tBbAiyc9P2jGRNtMSkCgYEAypHd
HCctNi/FwjulhttFx/rHYKhLidZDFYeiE/v45bN4yFm8x7R/b0iE7KaszX+Exdvt
SghaTdcG0Knyw1bpJVyusavPzpaJMjdJ6tcFhVAbAjm7enCIvGCSx+X3l5SiWg0A
R57hJglezIiVjv3aGwHwvlZvtszK6zV6oXFAu0ECgYAbjo46T4hyP5tJi93V5HDi
Ttiek7xRVxUl+iU7rWkGAXFpMLFteQEsRr7PJ/lemmEY5eTDAFMLy9FL2m9oQWCg
R8VdwSk8r9FGLS+9aKcV5PI/WEKlwgXinB3OhYimtiG2Cg5JCqIZFHxD6MjEGOiu
L8ktHMPvodBwNsSBULpG0QKBgBAplTfC1HOnWiMGOU3KPwYWt0O6CdTkmJOmL8Ni
blh9elyZ9FsGxsgtRBXRsqXuz7wtsQAgLHxbdLq/ZJQ7YfzOKU4ZxEnabvXnvWkU
YOdjHdSOoKvDQNWu6ucyLRAWFuISeXw9a/9p7ftpxm0TSgyvmfLF2MIAEwyzRqaM
77pBAoGAMmjmIJdjp+Ez8duyn3ieo36yrttF5NSsJLAbxFpdlc1gvtGCWW+9Cq0b
dxviW8+TFVEBl1O4f7HVm6EpTscdDxU+bCXWkfjuRb7Dy9GOtt9JPsX8MBTakzh3
vBgsyi/sN3RqRBcGU40fOoZyfAMT8s1m/uYv52O6IgeuZ/ujbjY= ||
-----END RSA PRIVATE KEY-----
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913231730.png)
---

## Level 17 to Level 18

**Objective:** The goal is to retrieve the password for the `bandit18` user.
- - **Commands Used:**
    - `ssh bandit17@bandit.labs.overthewire.org -p 2220`
    - `ssh -i bandit17.txt bandit17@localhost -p 2220`
    - `diff passwords.new passwords.old`
- **Steps:**
    1. Connected to SSH using the data provided
    2. First we needed to connect to the SSH using the private key, so we created  file in /tmp directory and changed permissions to 600 and used the command `ssh -i bandit17.txt bandit17@localhost -p 2220'
    3. To see the difference between the files we used `diff passwords.new passwords.old`. That showed us the line changed.
- **Password:** x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913232624.png)
---

## Level 18 to Level 19

**Objective:** The goal is to retrieve the password for the `bandit19` user.
- - **Commands Used:**
    - `ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme`
- **Steps:**
    1. Connected to SSH using the data provided
    2. To get the next password we need to use the cat command together with the ssh command as someone has modified **.bashrc** to log you out when you log in with SSH.
- **Password:** cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913233658.png)
---

## Level 19 to Level 20

**Objective:** The goal is to retrieve the password for the `bandit20` user.
- - **Commands Used:**
    - `ssh bandit19@bandit.labs.overthewire.org -p 2220`
    - `ls -l`
    - `./bandit20-do cat /etc/bandit_pass/bandit20`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. We did ls -l to see the listing, as we can see andit20-do, this allows us to run a command as bandit20 using bandit19.
    3. As we have access now we can cat the file in /etc by running this command `./bandit20-do cat /etc/bandit_pass/bandit20`. This showed us the password
- **Password:** 0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250913234157.png)
---

## Level 20 to Level 21

**Objective:** The goal is to retrieve the password for the `bandit21` user.
- - **Commands Used:**
    - `ssh bandit20@bandit.labs.overthewire.org -p 2220`
    - `ls -l`
    - `nc -l 4000`
    - `./suconnect 4000`
- **Steps:**
    1. Connected to SSH using the data provided
    2. We used the nc command and two terminals. First terminal we turned on the nc command to listen on our specific port in my case it was 4000
    3. Second terminal we sent a command using the setuid binary which was `./suconnect 4000` to our port.
    4. We then pasted our password on the first terminal and sent it. This checked the password and sent us the new password.
- **Password:** EeoULMCra2q0dSkYj561DX7s1CpBuOBt
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250914130946.png)
---

## Level 21 to Level 22

**Objective:** The goal is to retrieve the password for the `bandit22` user.
- - **Commands Used:**
    - `ssh bandit21@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `cat /etc/cron.d/cronjob_bandit22`
    - `cat /usr/bin/cronjob_bandit22.sh`
    - `cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. As stated we need to view the Cron directory and see which task is running for the Cron, we head over to the directory and find our user file name and display the content.
    3. The contents showed its running a reboot job from a script located in `/usr/bin`.
    4. To find where the password is we display that script using `cat` with the file path and name. our path path was `/tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv`. We use the cat command to view its contents and that's the password.
- **Password:** tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250914131927.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250914132407.png)
---

## Level 22 to Level 23

**Objective:** The goal is to retrieve the password for the `bandit23` user.
- - **Commands Used:**
    - `ssh bandit22@bandit.labs.overthewire.org -p 2220`
    - `cd`
    - `cat /usr/bin/cronjob_bandit23.sh`
    - `bash /usr/bin/cronjob_bandit23.sh`
    - `echo I am user bandit23 | md5sum`
    - `cat /tmp/8ca319486bfbbc3663ea0fbe81326349`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. We viewed the content of the cron file to see where the script it.
    3. We know that the script runs by user `bandit23`. If we run it we will be running it as user bandit22 which is incorrect. So we copy the line `echo I am user bandit23 | md5sum` and run it.
    4. It will give an output of hash, that hash will be the one which is stored in /tmp/ as it runs the same command hence hash will be same.
    5. I used the `cat` command and viewed the new password in the /tmp directory followed by the hash
- **Password:** 0Zf11ioIjMVN551jX3CmStKLYqjk54Ga
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250914155628.png)
---

## Level 23 to Level 24

**Objective:** The goal is to retrieve the password for the `bandit24` user.
- - **Commands Used:**
    - `ssh bandit23@bandit.labs.overthewire.org -p 2220`
    - `cd /var/spool/bandit24/foo`
    - `echo -e '#!/bin/bash\ncat /etc/bandit_pass/bandit24 > /tmp/bandit24_pass' > pass.sh`
    - `chmod +x pass.sh`
    - `cat /tmp/bandit24_pass`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. We viewed the cron file and also the script that runs.
    3. We proceeded into the directory shown within the script. Inorder for our script to run we need to create a shell script to copy the password from /etc/bandit_pass/bandit24 to the tmp directory
    4. We used the echo command because using nano and saving gives error and doesnt save. Then we changed permissions to make it executable and checked our tmp directory where we saved the file
    5. The new password was displayed using cat commnd and the file name with directory.
- **Password:** gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250914162604.png)
---
## Level 24 to Level 25

**Objective:** The goal is to retrieve the password for the `bandit25` user.
- - **Commands Used:**
    - `ssh bandit24@bandit.labs.overthewire.org -p 2220`
    - `for pin in $(seq -w 0000 9999); do echo "gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $pin"; done | nc localhost 30002`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. It is impossible to run `nc localhost 30002` and provide the password and pin for every single number.
    3. We automated the task by running the command in a loop sequence that checks for `<password> <pin>` as the password and pin are separated by space.
    4. We used the command `for pin in $(seq -w 0000 9999); do echo "gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $pin"; done | nc localhost 30002`.Once it got the correct pass and pin it displayed the password.
- **Password:** iCi86ttT4KSNe1armKiwbQNmB3YJP3q4
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250914163825.png)
---
## Level 25 to Level 26

**Objective:** The goal is to retrieve the password for the `bandit26` user.
- - **Commands Used:**
    - `ssh bandit25@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `v`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. We did ls -ls to see the listing, we saw we have a private key but if you use it it closes connection instant
    3. We viewed which shell bandit26 uses we saw its `/usr/bin/showtext`, we did cat on the file to see its contents
    4. Using more on the shell accessing vim by running v on the shell will take us into vim, within vim we can access password using :e /etc/bandit_pass/bandit26. This hsowed us the password of bandit26. But we still cant access the shell as its the same.
    5. We then set shell using vim by running `:set shell=/bin/bash` then we did :shell and it worked!
- **Password:** s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250916225104.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250916225344.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250916225617.png)
---
## Level 26 to Level 27

**Objective:** The goal is to retrieve the password for the `bandit27` user.
- - **Commands Used:**
    - `ls -l`
    - `./bandit27-do cat /etc/bandit_pass/bandit27`
- **Steps:**
    1. We were already in bandit26 user through level 25-26, in order to get password for  bandit27.
    2. We used the easy way which is running the password file as bandit27.
    3. To view password we did `./bandit27-do cat /etc/bandit_pass/bandit27`

- **Password:** upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250916230434.png)
---
## Level 27 to Level 28

**Objective:** The goal is to retrieve the password for the `bandit28` user.
- - **Commands Used:**
    - `ssh bandit27@bandit.labs.overthewire.org -p 2220`
    - ` mktemp -d`
    - `git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. We created a directory in /tmp using the command provided above.
    3. Once within the directory we had to clone the repo, to do so we ran this command `git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo`, we added the port within it also
    4. We then viewed the contents of the repo and it had a README file, did cat command and password was there.
- **Password:** Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250916231531.png)
---
## Level 28 to Level 29

**Objective:** The goal is to retrieve the password for the `bandit29` user.
- - **Commands Used:**
    - `ssh bandit28@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `git clone ssh://bandit28-git@localhost:2220/home/bandit28-git/repo`
    - `git log`
    - `git checkout <commit-id>`
- **Steps:**
    1. Connected to SSH using the data provided.
    2.  We created a directory in /tmp using the command provided above.
    3. Once within the directory we had to clone the repo, to do so we ran this command `git clone ssh://bandit28-git@localhost:2220/home/bandit28-git/repo`, we added the port within it also.
    4. Once in we viewed the README file, but the password was censored. So we checked git logs to see if previously there were any commits with the pasword. `git log`
    5. We saw there are some we tried to commit into the previous versions to see what was changed. we used `git checkout <commit-id>`. After choosing one commit we viewed the file again.

- **Password:** 4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250916232225.png)
- ![Screenshot](Screenshots/Pasted%20image%2020250916232242.png)
---
## Level 29 to Level 30

**Objective:** The goal is to retrieve the password for the `bandit30` user.
- - **Commands Used:**
    - `ssh bandit29@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `git clone ssh://bandit29-git@localhost:2220/home/bandit29-git/repo`
    - `git log`
    - `git checkout <BRANCH>`
- **Steps:**
    1. Connected to SSH using the data provided.
    2.  We created a directory in /tmp using the command provided above.
    3. Once within the directory we had to clone the repo, to do so we ran this command `git clone ssh://bandit29-git@localhost:2220/home/bandit29-git/repo`, we added the port within it also.
    4. Once in we viewed the README file, but the password was not seen. So we checked git logs to see if previously there were any commits with the password. `git log`. We did not find anything. We checked for clues maybe its on different branch we did `git branch -a`. This showed us all available branches.
    5. We saw there are some we tried to check in the dev branch, we got into it through `git checkout remotes/origin/dev` and did `cat README` to see if the password shows.

- Password: qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL

- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250917130805.png)
---
## Level 30 to Level 31

**Objective:** The goal is to retrieve the password for the `bandit31` user.
- - **Commands Used:**
    - `ssh bandit30@bandit.labs.overthewire.org -p 2220`
    - `ls`
    - `git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo`
    - `git log`
    - `git tag`
    - `git show`
- **Steps:**
    1. Connected to SSH using the data provided.
    2.  We created a directory in /tmp using the command provided above.
    3. Once within the directory we had to clone the repo, to do so we ran this command `git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo`, we added the port within it also.
    4. Once in we viewed the README file, but the password was not seen. So we checked git logs to see if previously there were any commits with the password. `git log`. We did not find anything. We checked for clues maybe its on different branch we did `git branch -a`. This showed us all available branches. But nothing there.
    5. We then checked if there were any tags by doing `git tag`. It showed there is one called secret
    6. To view the secret tag we used `git show secret`. This showed us the contents of the secret tag.

- **Password:** fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250917131439.png)
---
## Level 31 to Level 32

**Objective:** The goal is to retrieve the password for the `bandit32` user.
- - **Commands Used:**
     `ssh bandit31@bandit.labs.overthewire.org -p 2220`
    - `ls -la`
    - `git clone ssh://bandit31-git@localhost:2220/home/bandit31-git/repo`
    - `git add . && git commit -m "Added key.txt"`
    - `git push origin master`
- **Steps:**
    1. Connected to SSH using the data provided.
    2.  We created a directory in /tmp using the command provided above.
    3. Once within the directory we had to clone the repo, to do so we ran this command `git clone ssh://bandit31-git@localhost:2220/home/bandit31-git/repo`, we added the port within it also.
    4. Once in we viewed the README file, but the password was not seen. We had some instructions to push a file so as to get the new password.
    5. We checked for hidden files and saw `.gitignore` which shows that `*.txt`. It means all files with .txt extensions wont be pushed. We deleted the gitignore file and created our new txt file with the contents and pushed it
    6. We used the commands `git add . && git commit -m "Added key.txt"` and `git push origin master`. This then provided us the password.

- **Password:** 3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K
    
- **Screenshot:**![Screenshot](Screenshots/Pasted%20image%2020250917132413.png)
---
## Level 32 to Level 33

**Objective:** The goal is to retrieve the password for the `bandit33` user.
- - **Commands Used:**
    - `ssh bandit32@bandit.labs.overthewire.org -p 2220`
    - `ls -la`
    - `cat /etc/bandit_pass/bandit33`
    - `$0`
- **Steps:**
    1. Connected to SSH using the data provided.
    2. We realized we are in a different shell where any command u enter it makes it UPPERCASE and says command not found.
    3. We did $0 to spawn a new shell which allowed us to run certain commands, we then did ls -la to see the available shells.
    4. We then did cat into the location where passwords are stored. `cat /etc/bandit_pass/bandit33`

- **Password:** tQdtbs5D5i2vJwkO8mEyYEyTL8izoeJ0
    
- **Screenshot:** ![Screenshot](Screenshots/Pasted%20image%2020250917133515.png)
---
## Conclusion

Completing all the levels of the Bandit game, increased my skills on SSH, file permissions, git and command line tools due to using different commands. The Bandit game helped me develop useful and critical thinking skills, which even enabled me to read and understand the man pages of commands. It also taught me how to encode and decode files and other basic commands using OpenSSL too. Overall it has build strong foundational skills in Linux system for me.