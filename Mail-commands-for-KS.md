## Brief overview of mail shell

The mail shell, invoked by `lsmail`, is one of the shells available in the kernel that provides you basic mail functions, such as reading mail, reading encrypted mail, sending mail, listing mail, and so on. It supports folder management.

## All mail commands

1. [[`cd <directory>`|KS Mail Command cd]]: Changes directory to another mail folder.
1. [[`exit`|KS Mail Command exit]]: Exits the mail shell and returns to shell.
1. [[`list [page]`|KS Mail Command list]]: Lists messages. You can use page number to navigate your messages.
1. [[`lsdirs`|KS Mail Command lsdirs]]: Lists directories.
1. [[`mkdir <maildir>`|KS Mail Command mkdir]]: Makes a mail directory
1. [[`mv <mailid> <targetfolder>`|KS Mail Command mv]]: Moves a message to another directory.
1. [[`mvall <sendername> <targetfolder>`|KS Mail Command mvall]]: Moves all messages from a specified sender to another directory.
1. [[`read <mailid>`|KS Mail Command read]]: Reads a message.
1. [[`readenc <mailid>`|KS Mail Command readenc]]: Reads an encrypted message. You should have the sender's GPG public key.
1. [[`ren <oldname> <newname>`|KS Mail Command ren]]: Renames a directory.
1. [[`rm <mailid>`|KS Mail Command rm]]: Removes a message.
1. [[`rmall <sendername>`|KS Mail Command rmall]]: Removes all messages from a specified sender.
1. [[`rmdir <maildir>`|KS Mail Command rmdir]]: Removes a mail directory
1. [[`send`|KS Mail Command send]]: Sends mail.
1. [[`sendenc`|KS Mail Command sendenc]]: Sends encrypted mail. You should have your own private key, and the recipient should have your public key.

For more information about every command, see the right pane.