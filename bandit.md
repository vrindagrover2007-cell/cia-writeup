# Bandit Levels 0-5:
This writeup is all about how i passed each level along with the goal, my understanding and the output.

## Level 0:
The goal for this level was to login into the game using ssh which is secure shell. i installed git bash on my laptop to do the same. 
i used this command for the same: ssh bandit0@bandit.labs.overthewire.org -p 2220.

it then logged me into as bandit0 and asked for the password which was already given as bandit0 which i then added and i successfully got logged into the same. 
here we used ssh to connect to the server on port 2220.

## Level 0 -->1 :
The goal for this level was to login into level 1 with the password stored in a file called "readme" located in the home directory. 
As i was logged in into bandit0 i then used the command "ls" which showed me the file present in directory. 
then i used the command "cat readme", here cat is used to display the content of the given file and so the password was displayed. 
after copying the password, i logged out of bandit0 using "exit" command and then logged into the ssh again but this time using
ssh bandit1@bandit.labs.overthewire.org -p2220. here the bandit N( where n keeps changing with the level is used to log into the server)
after this we paste the password and this level got completed.

## Level 1 --> 2:
The goal for this level was to login into level 2 with the password stored in a file called "-" located in the home directory.
As already logged in bandit1, i then used the command "ls" which showed me the file present in the directory. 
now the clause here was that "-" cannot be used straightaway with cat as it wont show the text inside so we need a new way for it to function.

with the help of the resources given on the overthewire website, we got to know that we can open a file named “-” (dash) in the terminal with the command cat ./- 

using the command, "cat ./-", the password got displayed and then we followed the same steps used above to log into bandit2.

## Level 2 --> 3:
The goal for this level was to login into level 3 with the password stored in a file called "--spaces in this filename--" located in the home directory. 
As already logged in bandit2, i then used the command "ls" which showed me the file present in the directory. 
now the clause here was that "-" cannot be used straightaway with cat as it wont show the text inside so we need a new way for it to function. moreover,
there are spaces and according to the reading material given on the site we can see that for the specific file names having space we need to put "back slash" to
differentiate the space. 

moreover, here the command "cat ./--spaces\ in\ this\ filename--" will work, the "./" used for hyphen and "back slash" used in case for space.
we get the password using this and hence using the above method ie, exiting the current bandit and logging in into bandit3@bandit.labs.overthewire.org -p2220, we can put the password and login into bandit3 successfully.

## Level 3 --> 4:
The goal for this level was to login into level 4 with the password stored in a hidden file located in the "inhere" directory. 
As already logged in bandit3, i then used the following commands to retrieve the password.

bandit3@bandit:~$ ls -1    ( ls -1, this is used for detailed listing and hence we got the directory.)

inhere

bandit3@bandit:~$ cd inhere  ( cd ie change directory here is used to navigate to different directory and hence because we wanted to get into a different directory and not the home one, we used cd command.)

bandit3@bandit:~/inhere$ ls -al ( -al here is used to list all the files present in the particular directory)

total 12

drwxr-xr-x 2 root    root    4096 Oct 14 09:26 .

drwxr-xr-x 3 root    root    4096 Oct 14 09:26 ..

-rw-r----- 1 bandit4 bandit3   33 Oct 14 09:26 ...Hiding-From-You

bandit3@bandit:~/inhere$ cat ...Hiding-From-You  ( the hidden file present in the inhere directory is retrieved and hence we can see the pass aswell)

2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ

we get the password using this and hence using the above method ie, exiting the current bandit and logging in into bandit4@bandit.labs.overthewire.org -p2220, we can put the password and login into bandit4 successfully.

## Level 4 --> 5:
The goal for this level was to login into level 5 with the password which is stored in the only human-readable file in the "inhere" directory. 
As already logged in bandit4, i then used the following commands to retrieve the password.

bandit4@bandit:~$ ls -al ( -al used to display all the directories in the home directory)

total 24

drwxr-xr-x   3 root root 4096 Oct 14 09:26 .

drwxr-xr-x 150 root root 4096 Oct 14 09:29 ..

-rw-r--r--   1 root root  220 Mar 31  2024 .bash_logout

-rw-r--r--   1 root root 3851 Oct 14 09:19 .bashrc

drwxr-xr-x   2 root root 4096 Oct 14 09:26 inhere  ( the directory we need to search)

-rw-r--r--   1 root root  807 Mar 31  2024 .profile

bandit4@bandit:~$ cd inhere  ( navigating inside the new inhere directory)

bandit4@bandit:~/inhere$ ls -al  ( showing all files inside that particular directory)

total 48

drwxr-xr-x 2 root    root    4096 Oct 14 09:26 .

drwxr-xr-x 3 root    root    4096 Oct 14 09:26 ..

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file00

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file01

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file02

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file03

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file04

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file05

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file06

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file07

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file08

-rw-r----- 1 bandit5 bandit4   33 Oct 14 09:26 -file09

bandit4@bandit:~/inhere$ find . -type f | xargs file  ( as we wanted the human readable file so we use the find command particularly telling that the type of the file we want is human readable and xargs used can specify what kind of data is there in the particular file)

./-file02: OpenPGP Public Key

./-file04: data

./-file08: data

./-file00: data

./-file07: ASCII text   ( this is human readable file)

./-file06: data
./-file01: OpenPGP Public Key
./-file03: data
./-file05: data
./-file09: data

bandit4@bandit:~/inhere$ cat ./-file07 ( using cat to get the pass )

4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw  ( password retrieved)

bandit4@bandit:~/inhere$ exit

now, exiting and following the same procedure and logging in into bandit5 using the password.

## Level 5 --> 6:
The goal for this level was to login into level 6 with the password which is stored  stored in a file somewhere under the inhere directory and has all of the following properties:

human-readable,
1033 bytes in size,
not executable
As already logged in bandit5, i then used the following commands to retrieve the password.

bandit5@bandit:~$ ls -al ( finding all directories)

total 24
drwxr-xr-x   3 root root    4096 Oct 14 09:26 .

drwxr-xr-x 150 root root    4096 Oct 14 09:29 ..

-rw-r--r--   1 root root     220 Mar 31  2024 .bash_logout

-rw-r--r--   1 root root    3851 Oct 14 09:19 .bashrc

drwxr-x---  22 root bandit5 4096 Oct 14 09:26 inhere ( the directory we want to search) 

-rw-r--r--   1 root root     807 Mar 31  2024 .profile

bandit5@bandit:~$ cd inhere ( getting inside the directory)

bandit5@bandit:~/inhere$ ls -al ( displaying all the files)

total 88
drwxr-x--- 22 root bandit5 4096 Oct 14 09:26 .

drwxr-xr-x  3 root root    4096 Oct 14 09:26 ..

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere00

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere01

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere02

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere03

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere04

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere05

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere06

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere07

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere08

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere09

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere10

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere11

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere12

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere13

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere14

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere15

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere16

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere17

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere18

drwxr-x---  2 root bandit5 4096 Oct 14 09:26 maybehere19


bandit5@bandit:~/inhere$ find . -type f -size 1033c ! -executable  ( specifying that we need a file whose size is 1033 (c is used for bytes) and ! used for not executable)

./maybehere07/.file2   ( we get the file )

bandit5@bandit:~/inhere$ cat ./maybehere07/.file2  ( displaying the pass inside the file)

HWasnPhtq9AVKe0dmk45nxy20cvUa6EG ( pass retrieved)

bandit5@bandit:~/inhere$ exit

now, exiting and following the same procedure and logging in into bandit6 using the password.

### Here's how i solved the levels. this was very new to me so i took help from their website and youtube aswell. i learnt new things because of this.
