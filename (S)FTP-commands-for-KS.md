## Commands for (S)FTP client for KS

The commands below are available for the (S)FTP client that is built-in to KS. Some of the commands are available only for FTP shells.

## Administrative commands

1. [[`cp <source> <destination>`|KS FTP Command cp]]: Copies a file to the server
1. [[`del <file/directory>`|KS (S)FTP Command del]]: You can delete unwanted files from the server
1. [[`mv <source> <destination>`|KS FTP Command mv]]: Moves a remote file to another remote directory
1. [[`put <file>`|KS (S)FTP Command put]]: Send your local file to the server
1. [[`perm <file> <permnumber>`|KS FTP Command perm]]: Sets file permissions. This only works on FTP servers that run on Unix.

## Normal user commands

1. [[`pwdl`|KS (S)FTP Command pwdl]]: Get your current working local directory
1. [[`pwdr`|KS (S)FTP Command pwdr]]: Get your current working server directory
1. [[`cdl <directory/..>`|KS (S)FTP Command cdl]]: Changes your local directory to another directory that exists
1. [[`cdr <directory/..>`|KS (S)FTP Command cdr]]: Changes your remote directory to another directory that exists in the server
1. [[`connect <address>`|KS (S)FTP Command connect]]: Lets you communicate with the server, and with the credentials if specified
1. [[`disconnect`|KS (S)FTP Command disconnect]]: When you're finished communicating with the server, use this command to let the server know that you're leaving
1. [[`get <file>`|KS (S)FTP Command get]]: Gets the remote file from the server to your current local working directory
1. [[`lsl [folder/..]`|KS (S)FTP Command lsl]]: Lists the contents of your current working directory, or specified directory
1. [[`lsr [folder/..]`|KS (S)FTP Command lsr]]: Lists the contents of your current working server directory, or specified directory
1. [[`quickconnect`|KS (S)FTP Command quickconnect]]: Use the speed dial to quickly connect to any FTP server. Automatically filled when connecting to a server for the first time.
1. [[`type <a/b>`|KS FTP Command type]]: Changes the data type (ASCII, Binary)

For more information about every command, see the right pane.