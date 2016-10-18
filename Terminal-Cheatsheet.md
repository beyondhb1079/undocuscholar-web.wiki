These are the basic commands you need to know on the terminal

## Barebones
Command|Meaning
---|---
ls|list files and directories
cd _directory_|change the current directory to _directory_
cd ..|change to parent directory
pwd|display the path of the current directory
git _command_|see this Git [[cheatsheet|https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf]].
git checkout -b _name_ | Creates and checks out the branch _name_.
git rebase master | Pull in the changes from the master branch and replays your work on top of it.

## Other useful ones
Command|Meaning
---|---
ls -a|list all files and directories
mkdir _dir_|make a directory called _dir_
cd _directory_|change the current directory to _directory_
cd|change to home-directory
cd ~|change to home-directory
cp _file1_ _file2_|copy _file1_ and call it _file2_
mv _file1_ _file2_|move or rename _file1_ to _file2_
rm _file_|remove _file_ (Warning: you can't reverse this!)
grep _keyword_ _file_|search _file_ for the word _keyword_
wc _file_|count number of lines/words/characters in _file_
man _command_|read the documentation on _command_
_command_ --help|provides help with the _command_

These descriptions were taken from [this tutorial](http://www.ee.surrey.ac.uk/Teaching/Unix/). Check it out if you want to learn about the other cool stuff you can do on the terminal.