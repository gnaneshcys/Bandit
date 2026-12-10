```BANDIT 0``` :
 > ssh(secure shell) command is a terminal tool used to connect or control computer over a encrypted network.
 > ssh basic syntax is username@hostname and to specify port number we use -p. 
 > so we enter ssh bandit0@bandit.labs.overthewire.org -p 2220 and bandit0 as password to connect to bandit.

BANDIT 0 -- 1:
> The password for next level is in readme file .So, we need to verify that the readme  file is in home directory by using ls command. Next we need to run 'cat readme' to read the contents of the file.

BANDIT 1 -- 2:
> Connect to level1 by using ssh command. Verify the file '-' exists in your home directory  by using ls command .
> Next we need to give prefix for the filename with ./ so cat treats it as a file path instead of typing 'cat -' as cat command treat '-' as a flag . 

BANDIT 2 -- 3:
> connect to the level2 by using ssh command. Verify the file '--spaces in this filename--' exists in your home directory . 
> Next we need to give prefix for the filename with ./ so cat treats it as a file path
and also we need to keep "" for the entire file name to treat it as a single file name.

BANDIT 3 -- 4:
> connect to the level3 by using ssh command. 
