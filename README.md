# Linux Command CheatSheet 
## Linux Command Category
> Linux has 8 type of commands 

> 1- User Commands

>2-System Calls

>3-C Library Functions

>4-Devices and Special Files

>5-File Formats and Conventions

>6-Games

>7-Miscellaneous

> 8-System administration tools and Daemons Description 

# Redirection
> Redirection lets you change data flow 
> defualt data flow in linux is STDIN stdin stderr

> Usefull when you want to keep track of errors | outputs in system by redirecting error or output to log file 

> default output,error is Terminal default intput is Keyboard

> here is how redirection works in every command 

> 0 for input sign  0> | 0>>

> 2  for error with sign  2> || 2>>

> 1 for output sign  1> || 1>>

```
cat > date.txt

cat 0< date.txt  1>> date.txt

cat 2>> date.txt

cat 1>> date.txt

cat < date.txt cat >> date.txt

```

# Pipes 
> Redirection breakes Pipelines to save data and take snapshot use `tee` without breaking pipeline

> if command doesn't accept stdin but you want pipe to it use xargs

> a pipe lets you to connect STDOUT of a command to STDIN another command 

> pipe sign is | in commmand 

> here is some example with pipes and redirection 
## Example
```
date | cut --delimiter " " --field 1 
date | cut --delimiter " " --fields 1 | cat >> date.txt
date | cut --delimiter " " --fields 1 | cat >> date.txt
```
> in example above `date` output is `cut` input 

> you will see weekday after run it

> `cut` command lets you to cut a item based on a delimiter field
## Commands Summary
> `tty` show you running terminals with path of them 

> `cat` concatenate files and print on the standard output

> `man` enter man before any command brings up manual 

> `which` shows installtion path 

# Tee 
> `tee` - read from stdin and write to stdout and files

> in other word `tee` lets you flow data vertically in a pipe and take a snapshot of data

```
date | tee fulldate.txt | cut --delimiter " " --field 1
```
# XARGS
### Xargs is for passing stdout as command line args

> commands with xargs can still have their own arguments

> for example :

```
date | xargs echo 
filesToDelete.txt | xargs rm
```
# Aliases
### You can create command aliases with a .bash_aliases file
 
> [!NOTE]
> Here is a example of getdate 

```

alias getdate='date | tee /home/khodehm/date/fulldate.txt | cut --delimiter " " --field 1 | tee /home/khodehm/date/short.txt | xargs echo hello' 
```
# File System Commands 

> `ls` lists  directory content to stdout
> example `ls -la`

> `pwd` prints working directory to stdout

> `cd` changes directory
> Example `cd` + directory name  `cd ~/Downloads`
```
cd 
cd ..

```
## WildCards 
### * wildcard matches any text or number 

> for example if i want all directory contents listed i use `ls *`

> more examples of * wildcard 
```
ls  D*
ls *.txt

```
> [!TIP] 
> ? wildcard works same as *  with specified Length.

> [!TIP]
> `ls ??.txt` shows all .txt files that have 2 word name.

> [!TIP]
> [] wildcard only matches specified char-numbers in brakets.

> [!TIP]
> `ls file[0-9].txt` shows files with file1.txt pattern.

> [!TIP]
> `ls file[A-Z].txt` shows files like fileA.txt.

> [!IMPORTANT]
> more advanced examples:

```
ls file[0-9][a-z][A-Z].txt
ls [0-9][A-Z].txt

```
## Create directory and files 
> `mkdir` create new empty dir 

> `mkdir newdirectory` 

> `mkdir -p firstdir/seconddir/third/dir`

> `touch` create new empty file 

> ` touch newfile.txt`
## Creating files folders with Brace Expansion 
### lets you create multipe file - directory at the same time 

> ` mkdir {jan,feb,mar,apr,may,jun,jul,aug,sep,oct,nov,dec}_{2017..2026}`

> `touch {jan,feb,mar,apr,may,jun,jul,aug,sep,oct,nov,dec}_{2017..2026}/file{0..100}.md`

