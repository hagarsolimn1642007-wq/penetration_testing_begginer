# Linux Commands Summary

## Command 1

- `ls`: Lists files and directories in the current location.
- `ls -a`: Displays hidden and non-hidden files and directories.
- `ls -l`: Displays files and directories with more information, such as permissions, owner, and date.
- `ls -al` or `ls -la`: Combines both options.
- `pwd`: Displays the current working directory.
- `cd`: Changes the current directory.
- `man`: Displays the manual information for a command. Example: `man ls`. Press `q` to quit.
- `--help`: Displays help information about a command. Example: `cd --help`.
- `cp`: Copies a file to another location or copies it with a new name.
- `touch`: Creates an empty file.
- `mv`: Moves a file to another location or renames a file.
- `mkdir`: Creates a directory.
- `rmdir`: Removes an empty directory.
- `rm`: Removes a file.
- `rm -r`: Removes a directory and its contents, even if it is not empty.
- `cat`: Displays the contents of a file.
- `nano`: Opens a text editor in the terminal to create or edit files. To save, press Ctrl + X, then Y, then Enter.
- `Tab`: Used for auto-completion.

## Command 2

- `grep`: Searches for a specific word or text inside a file and displays the lines that contain it.
- `head`: Displays the first 10 lines of a file by default.
- `head -n`: Specifies the number of lines to display from the beginning of a file.
- `tail`: Displays the last 10 lines of a file by default.
- `tail -n`: Specifies the number of lines to display from the end of a file.
- `tail -f`: Continuously monitors a file and displays new content added to it. It can be used with log files.
- `less`: Displays file contents one screen at a time. Press Enter to move forward.
- `ps aux`: Displays the processes running on the system.
- `lsof`: Lists open files.
- `lsof -i`: Displays open files associated with Internet or network connections.
- `netstat -ant`: Displays current TCP network connections.
- `ifconfig`: Displays network information such as IP address, netmask, broadcast, and MAC address.
- `sort`: Sorts the lines of a file. To save the sorted output in another file, use `>`.

## Command 3

- `uniq`: Removes duplicate consecutive lines.
- `sort file.txt | uniq`: Sorts the file first, then removes duplicate lines.
- `sort file.txt | uniq > unique_file.txt`: Saves the output in a new file.
- `stat`: Displays information about a file, such as its name, size, blocks, owner, group, and dates.
- `ping`: Tests the connection between your device and an external host or server, such as Google.
- `whoami`: Displays the current username.
- `passwd`: Changes the current user's password. It asks for the old password and then the new password twice.
- `kill`: Terminates a process using its PID.
- `find`: Searches for files and directories.
- `find / -name "*.txt"`: Searches from the root directory for files with names ending in `.txt`.
- `sudo find / -name "*.txt"`: Runs the search with elevated privileges.
- `ln`: Creates a Hard Link.
- `ln -s`: Creates a Symbolic Link (Soft Link).

## Hard Link and Soft Link

- **Hard Link:** Creates another name for the same file. If the original file name is deleted, the Hard Link still works.
- **Soft Link:** Points to the original file path. If the original file is deleted, the Soft Link becomes broken.

## Symbols and Options

- `-a`: Displays all files, including hidden files.
- `-l`: Displays files in long format with more information.
- `-r`: Used to remove a directory and its contents.
- `-n`: Specifies the number of lines.
- `-f`: Used with `tail` to continuously monitor a file.
- `-i`: Used with `lsof` to display network-related open files.
- `-s`: Used with `ln` to create a Symbolic Link.
- `|`: Passes the output of one command as input to another command.
- `>`: Redirects the output to a file.
- `*`: Used to match file names.