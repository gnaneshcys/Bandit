```BANDIT 0``` :

  ssh(secure shell) command is a terminal tool used to connect or control computer over a encrypted network.
ssh basic syntax is username@hostname and to specify port number we use -p.``` 
so we enter ssh bandit0@bandit.labs.overthewire.org -p 2220 and bandit0 as password to connect to bandit.

```BANDIT 0 -- 1```:

The password for next level is in readme file .So, we need to verify that the readme  file is in home directory by using ls command. Next we need to run 'cat readme' to read the contents of the file.password for next level is 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR.
```
Commands used:
ls           
cat readme
```

```BANDIT 1 -- 2```:

 Connect to level1 by using ssh command. Verify the file '-' exists in your home directory  by using ls command .
 Next we need to give prefix for the filename with ./ so cat treats it as a file path instead of typing 'cat -' as cat command treat '-' as a flag .Password for next level is PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```
 Commands used:
 ls
cat ./-
```     

```BANDIT 2 -- 3```:

 connect to the level2 by using ssh command. Verify the file '--spaces in this filename--' exists in your home directory . 
 Next we need to give prefix for the filename with ./ so cat treats it as a file path
and also we need to keep "" for the entire file name to treat it as a single file name.Password for next level is 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```
Commands used:
 ls
 cat "./spaces in this filename"  
```
```BANDIT 3 -- 4```:

connect to the level3 by using ssh command. The password was in a hidden file inside the inhere folder. I went into the folder with cd and used ls -a to show the hidden files, which start with a dot. Then I opened the hidden file with cat and got the password.Password for next level is xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```
 Commands used:
 cd inhere
ls -a  
cat .hidden  
```
```BANDIT 4 -- 5```:

The inhere folder had many files with names starting with a dash. I used the file command to check the type of each file. Only one file had human-readable text, so I opened it with cat and got the password.Password for next level is 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```
Commands used:
cd inhere
file ./*      ```# tells the type of every file```
cat ./-file07  
```
```BANDIT 5 -- 6```:

In this level, I had to find one file inside  with a given size and other conditions. I used the find command with the size 1033 bytes and the not-executable option. It showed only one file, and I opened it with cat to get the password.Password for next level is pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
```
Commands used:
cd inhere
find . -type f -size 1033c ! -executable      ```# searches by type, size and permission```
cat ./maybehere07/.file2                     ``` # path shown by find```
```
```BANDIT 6 -- 7```:

 It had the owner bandit7, the group bandit6 and a size of 33 bytes. I used find from the root folder with these conditions and added 2>/dev/null to hide the error messages. I opened the file it showed and got the password.Password for next level is Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3

```
Commands used:
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null      ```# 2>/dev/null hides "permission denied" errors (or) we can use 2>&-```
cat /var/lib/dpkg/info/bandit7.password
```
```BANDIT 7 -- 8```:

The password was in the file data.txt next to the word millionth. I used the grep command to search for the word, and it printed the line with the password.Password for next level is VR1ljMayciFxbnUokuQmJFw6QC9VKtub
```
Commands used:
grep millionth data.txt       ``` # shows only the line that has this word```
```
```BANDIT 8 -- 9```:

The password was the only line in data.txt that appeared one time, and all other lines were repeated. I used the sort command first, because uniq only works on lines that are next to each other. Then I used uniq -u to show the single line, which was the password.Password for next level is EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```
Commands used:
sort data.txt | uniq -u       ```# sort arranges lines, uniq -u shows lines that occur only once.```
```
```BANDIT 9 -- 10```:

The file data.txt had  unreadable data. I used the strings command to take only the readable text and used grep to find the lines with equal signs. The password was written after those signs.Password for next level is B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
```
Commands used:
strings data.txt | grep "=="         ```# strings shows readable text, grep filters it.```
```
```BANDIT 10 -- 11```:

The data in data.txt was encoded in base64. I used the base64 command with the -d option to decode it. The decoded text showed the password.Password for next level is YfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```
Commands used:
base64 -d data.txt        ```# -d means decode```
```
```BANDIT 11 -- 12```:

In this level, all the letters in data.txt were rotated by 13 places . I used the tr command to move the letters back to normal. After that, the text became normal and showed the password.Password for next level is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```
Commands used:
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'        ```# swaps every letter by 13 places```
```
```Level 12 to 13```

I made a temporary folder, copied the file there and changed it back to a normal file with xxd -r. Then I kept checking the type with the file command and opened it with gzip, bzip2 or tar until I got the password.
The password for the next level is **qQYQiHOBPR8zR61qxYqX45quvihF2uzk**
```
mktemp -d
mkdir first  (in tmp)
cp data.txt /tmp/first/mydir
xxd -r data.txt > mydir     
file mydir
mv mydir mydir.gz
gzip -d mydir.gz
mv mydir mydir.bz2
bzip2 -d mydir.bz2
mv mydir mydir.tar
tar -xf mydir.tar```
cat data8.bin
```


```Level 13 to 14```

I used cat command and copied the txt  and left the bandit server , used nano command to store the text in the file key and  changed the permissions of file key .used the ssh and logined , used ls and got the password.The password for the next level is **aaWecNkG4FhxJQxz07uiwzVP6bJiYS65**
```
cat ssh.privatekey
chmod 600 key
ssh -i key bandit14@bandit.labs.overthewire.org -p 2220
```

```Level 14 to 15```

 I had to send the current password to port 30000 on localhost. I used the nc (netcat) command to connect to that port. After I typed the password, the server replied with the password of the next level.
The password for the next level is **pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7**
```
nc localhost 30000   
```

```Level 15 to 16```

This time the password had to be sent to port 30001, but using SSL. I used the openssl s_client command to make a secure connection to that port. After I sent the current password, the server gave me the next password.
The password for the next level is **kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V**

```
openssl s_client -connect localhost:30001   
```

```Level 16 to 17```

I had to find which port between 31000 and 32000 was open and used SSL. I scanned the ports with nmap and then tried the open ones with openssl s_client. Only one port gave back a private key instead of repeating my message. I saved this key in a file named key, gave it safe permission and used it to log into the next level.
The password for the next level is **pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2**
```
nmap -p 31000-32000 localhost                
openssl s_client -connect localhost:31790    
chmod 600 key                     
ssh -i key bandit17@bandit.labs.overthewire.org -p 2220
```

```Level 17 to 18```

There were two files, passwords.old and passwords.new, and the password was the only line that was changed. I used the diff command to compare both files. The line shown from the new file was the password.
The password for the next level is **OQxXZjELndr90zuhOTDYBEomI0SZITXI**
```
diff passwords.old passwords.new   
```

```Level 18 to 19```

 I gave the command in the ssh line itself, before the login finished. This way the readme file was shown and I got the password.
The password for the next level is **KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI**
```
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme  
```
```Level 19 to 20```

there was a special program named bandit20-do that runs commands as the user bandit20. I used it to read the password file of bandit20. The command printed the password on the screen.
The password for the next level is **pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA**
```
./bandit20-do cat /etc/bandit_pass/bandit20  
```

```Level 20 to 21```

There was a program named suconnect that connects to a port and checks if the given password is correct. First I started a listener with nc on one terminal and put the current password into it in the background. Then I ran suconnect on the another terminal, and it sent back the next password in firat terminal.
The password for the next level is **bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY**
```
 nc -lvp 1234 &   
./suconnect 1234                            
```
