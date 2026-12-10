```BANDIT 0``` :
 > ssh(secure shell) command is a terminal tool used to connect or control computer over a encrypted network.
 > ssh basic syntax is username@hostname and to specify port number we use -p. 
 > so we enter ssh bandit0@bandit.labs.overthewire.org -p 2220 and bandit0 as password to connect to bandit.

```BANDIT 0 -- 1```:
> The password for next level is in readme file .So, we need to verify that the readme  file is in home directory by using ls command. Next we need to run 'cat readme' to read the contents of the file.
Commands used:/
 ***ls***            # shows the files in the folder
cat readme/    # shows what is written inside the file

```BANDIT 1 -- 2```:
> Connect to level1 by using ssh command. Verify the file '-' exists in your home directory  by using ls command .
> Next we need to give prefix for the filename with ./ so cat treats it as a file path instead of typing 'cat -' as cat command treat '-' as a flag .
> Commands used:
>  ls
cat ./-       # ./ makes the dash be read as a file name

```BANDIT 2 -- 3```:
> connect to the level2 by using ssh command. Verify the file '--spaces in this filename--' exists in your home directory . 
> Next we need to give prefix for the filename with ./ so cat treats it as a file path
and also we need to keep "" for the entire file name to treat it as a single file name.
> Commands used:
> ls
cat "./spaces in this filename"   # quotes keep the whole name together

```BANDIT 3 -- 4```:
> connect to the level3 by using ssh command. The password was in a hidden file inside the inhere folder. I went into the folder with cd and used ls -a to show the hidden files, which start with a dot. Then I opened the hidden file with cat and got the password.
> Commands used:
> cd inhere
ls -a          # -a shows hidden files too
cat .hidden    # hidden file name may be different, use the name shown by ls -a

```BANDIT 4 -- 5```:
>The inhere folder had many files with names starting with a dash. I used the file command to check the type of each file. Only one file had human-readable text, so I opened it with cat and got the password.
>Commands used:
>cd inhere
file ./*       # tells the type of every file
cat ./-file07  # the file that showed "ASCII text"

```BANDIT 5 -- 6```:
>In this level, I had to find one file inside many folders with a given size and some other conditions. I used the find command with the size 1033 bytes and the not-executable option. It showed only one file, and I opened it with cat to get the password.
>Commands used:
>cd inhere
find . -type f -size 1033c ! -executable   # searches by type, size and permission
cat ./maybehere07/.file2                   # path shown by find

```BANDIT 6 -- 7```:
>The password file was somewhere on the whole server. It had the owner bandit7, the group bandit6 and a size of 33 bytes. I used find from the root folder with these conditions and added 2>/dev/null to hide the error messages. I opened the file it showed and got the password.
>Commands used:
>find / -user bandit7 -group bandit6 -size 33c 2>/dev/null   # 2>/dev/null hides "permission denied" errors
cat /var/lib/dpkg/info/bandit7.password

```BANDIT 7 -- 8```:
>The password was in the file data.txt next to the word millionth. I used the grep command to search for the word, and it printed the line with the password.
>Commands used:
>grep millionth data.txt   # shows only the line that has this word

```BANDIT 8 -- 9```:
>The password was the only line in data.txt that appeared one time, and all other lines were repeated. I used the sort command first, because uniq only works on lines that are next to each other. Then I used uniq -u to show the single line, which was the password.
>Commands used:
>sort data.txt | uniq -u   # sort arranges lines, uniq -u shows lines that occur only once.

```BANDIT 9 -- 10```:
>The file data.txt had  unreadable data. I used the strings command to take out only the readable text and used grep to find the lines with several equal signs. The password was written after those signs.
>Commands used:
>strings data.txt | grep "=="   # strings shows readable text, grep filters it.

```BANDIT 10 -- 11```:
>The data in data.txt was encoded in base64. I used the base64 command with the -d option to decode it. The decoded text showed the password.
>Commands used:
>base64 -d data.txt   # -d means decode

```BANDIT 11 -- 12```:
>In this level, all the letters in data.txt were rotated by 13 places (ROT13). I used the tr command to move the letters back to normal. After that, the text became readable and showed the password.
>Commands used:
>cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'   # swaps every letter by 13 places
