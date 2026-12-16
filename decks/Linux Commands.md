## Getting around

Which command shows the folder you're in?::`pwd`

Which command lists every file with its details, hidden ones too?::`ls -la`

Which command goes up one folder?::`cd ..`

Which command goes back to the folder you were in before?::`cd -`

In a path, `~` is your ==home folder==.

## Files and folders

Which command makes a folder, and any missing folders above it?::`mkdir -p <path>`

Which command makes an empty file?::`touch <file>`

Which command copies a folder and everything in it?::`cp -r <from> <to>`

Which command moves or renames a file?::`mv <from> <to>`

Which command deletes a folder and everything in it?::`rm -r <folder>` *there's no trash, so you can't get it back*

Which command makes a link that points to another file?::`ln -s <file> <link>`

## Reading files

Which command prints a whole file?::`cat <file>`

Which command opens a long file so you can scroll through it?::`less <file>` *press q to leave*

Which command shows the first lines of a file?::`head <file>`

Which command shows new lines as they're added to a file?::`tail -f <file>` *good for watching a log*

Which command counts the lines in a file?::`wc -l <file>`

Which command shows the differences between two files?::`diff <one> <two>`

## Finding things

Which command searches for text in every file under a folder?::`grep -r "<text>" <folder>`

Find every file that ends in `.log` under the folder you're in.
?
```sh
find . -name "*.log"
```

Which command shows where a program is?::`which <program>`

Which command opens the manual for another command?::`man <command>`

## Permissions

Which command makes a script something you can run?::`chmod +x <file>`

Which command changes who owns a file?::`chown <user> <file>`

Which command runs another command as the administrator?::`sudo <command>`

What do the numbers in `chmod` add up from?
?
- `4`: read
- `2`: write
- `1`: run

With `chmod 644`, the owner can read and write, and everyone else can only ==read==.

## Programs that are running

Which command lists every program that's running?::`ps aux`

Which command shows what's using the processor and memory right now?::`top`

Which command asks a program to stop?::`kill <pid>`

Which command stops a program that won't listen?::`kill -9 <pid>` *it gets no chance to save*

Which keys stop the program in front of you?::Control and C

What does `&` at the end of a command do?::It runs the command in the background, so you can keep typing.

## The computer

Which command shows how full each disk is?::`df -h`

Which command shows how much space a folder takes?::`du -sh <folder>`

Which command shows how much memory is free?::`free -h`

## Network

Which command opens a shell on another computer?::`ssh <user>@<host>`

Which command copies a file to or from another computer?::`scp <from> <to>`

Which command gets a web address and prints what comes back?::`curl <url>`

Which command checks whether another computer answers?::`ping <host>`

Which command shows your network addresses?::`ip addr`

## Joining commands

What does `|` do?::It sends the output of one command to the next one.

What is the difference between `>` and `>>`?
?
- `>` replaces what's in the file
- `>>` adds to the end of it

What does `&&` between two commands do?::It runs the second one only if the first one worked.

Count how many times each line appears in `names.txt`, with the most common first.
?
```sh
sort names.txt | uniq -c | sort -rn
```
