## Commands for KS

The below commands for Kernel Simulator can be used in the normal UESH shell, the one that is started after you log in to your account. Some have arguments, and some don't.

## Administrative commands

1. [[`adduser <username> <password>`|KS Command adduser]]: You can add the user's name whenever you need, with the password if required. However, passwords are required to ensure security.
1. [[`alias <add/rem> <aliastype> <alias> <command>`|KS Command alias]]: You can manage your aliases to commands so you don't have to type long commands.
1. [[`arginj <arguments>`|KS Command arginj]]: You can inject arguments into the kernel so that when you reboot, the arguments that are injected will be run.
1. [[`blockdbgdev <address>`|KS Command blockdbgdev]]: You can block an IP address of a debug device to prevent it from entering remote debug until it's unblocked.
1. [[`cdbglog`|KS Command cdbglog]]: You can clear debug log, resetting the size to 0
1. [[`chhostname <Hostname>`|KS Command chhostname]]: You can change your hostname of your kernel to personalize things. It has an argument of `chhostname <AnyHostName>.`
1. [[`chlang <language>`|KS Command chlang]]: Changes your language
1. [[`chmal [anything]`|KS Command chmal]]: You can change your message of the day after login, and it supports the same placeholders.
1. [[`chmotd [anything]`|KS Command chmotd]]: You can change your message of the day, and you can include your own placeholders, including `<user>` which stands for username, `<shortdate>` for the short date in "MM/DD/YYYY" format, `<longdate>` for the long date that looks like "Saturday, December 1, 2018", `<shorttime>` for the short time in "HH:MM" format, `<longtime>` for the long time in "HH:MM:SS AM/PM" format, `<timezone>` for the standard time zone (eg. Egypt Standard Time), `<summertimezone>` for the daylight time zone name (eg. Syria Daylight Time).
1. [[`chpwd <username> <password> <newpassword> <newpassword>`|KS Command chpwd]]: You can change your password, or someone else's password.
1. [[`chusrname <oldname> <newname>`|KS Command chusrname]]: You can change your username, or someone else's name, although if you changed your own username to new name, you'll be signed out immediately.
1. [[`disconndbgdev <address>`|KS Command disconndbgdev]]: Disconnects a debug device
1. [[`lsdbgdev`|KS Command lsdbgdev]]: Lists all debug devices that are connected
1. [[`netinfo`|KS Command netinfo]]: You can check your network status and network interface information, including WiFi support. You can also use this for troubleshooting problems with the network, and you can look at the packets that has an error.
1. [[`perm <username> <permtype> <1=Allow/2=Disallow>`|KS Command perm]]: You can manage user's permission settings. Right now, we only support disabling and enabling accounts, as well as making the specified user administrator.
1. [[`rmuser <username>`|KS Command rmuser]]: You can remove usernames, but you can't remove yours, if the specified user doesn't want to use the computer, or is uninvited, or is redundant.
1. [[`rdebug`|KS Command rdebug]]: Enables or disables remote debugging functionality
1. [[`reloadconfig`|KS Command reloadconfig]]: You can reload the configuration file to read the new changes, but the changes will be applied after you restart the kernel.
1. [[`reloadmods`|KS Command reloadmods]]: Reloads all the kernel modifications
1. [[`reloadsaver <modName.ss.vb/modName.ss.cs>`|KS Command reloadsaver]]: Reloads the specified screensaver mod file
1. [[`rexec <address> <command>`|KS Command rexec]]: Remotely executes a command in another kernel instance (other PC)
1. [[`savecurrdir`|KS Command savecurrdir]]: Saves the current directory information to kernel config.
1. [[`setsaver <saver/modName.ss.vb/modName.ss.cs>`|KS Command setsaver]]: You can set your screensaver of your choice or your customized one as the default one, and if you plan to use customized screensavers, you should name your extension as `<ScreensaverName>SS.m` to be recognized as a screensaver, not as an extension.
1. [[`settings`|KS Command settings]]: Changes kernel settings.
1. [[`unblockdbgdev <address>`|KS Command unblockdbgdev]]: You can unblock an IP address so it can enter remote debug again.
1. [[`update`|KS Command update]]: Checks for updates, and if it found one, it tells you.

## Normal user commands

1. [[`chattr <file> +/-<attrib>`|KS Command chattr]]: Changes the attributes of a file
1. [[`chdir <directory>`|KS Command chdir]]: You can change your working directory.
1. [[`cls`|KS Command cls]]: To clear your screen from text.
1. [[`calc <expression>`|KS Command calc]]: It's back! The Calculator calculates the formulas like `4 / 2`.
1. [[`copy <source> <target>`|KS Command copy]]: Copies the source file to the destination
1. [[`dirinfo <directory>`|KS Command dirinfo]]: Gets directory information
1. [[`dismissnotif <notifnum>`|KS Command dismissnotif]]: Dismisses a specific notification.
1. [[`edit <textfile>`|KS Command edit]]: Opens the text editor shell to an existing text file.
1. [[`fileinfo <file>`|KS Command fileinfo]]: Gets file information
1. [[`firedevents`|KS Command firedevents]]: Lists all fired events
1. [[`ftp [address]`|KS Command ftp]]: You can transfer files from/to an FTP server, and interact with the servers.
1. [[`get <URL> [username]`|KS Command get]]: Downloads a file from the specified URL.
1. [[`gettimeinfo <date>`|KS Command gettimeinfo]]: Gets the time information for the specified time
1. [[`hwinfo`|KS Command hwinfo]]: Shows hardware information
1. [[`jsonbeautify <jsonfile>`|KS Command jsonbeautify]]: Beautifies the JSON file
1. [[`list [directory]`|KS Command list]]: You can list your current working directory, or another directory.
1. [[`lockscreen`|KS Command lockscreen]]: You can lock your screen and show your default screensaver set by you or by the kernel. Default screensaver is Matrix.
1. [[`loteresp`|KS Command loteresp]]: Starts the Love/Hate comment responder game
1. [[`logout`|KS Command logout]]: You can log off your account when you're finished working.
1. [[`lsmail [mailaddress]`|KS Command lsmail]]: Opens the mail shell to your mail account.
1. [[`mathbee`|KS Command mathbee]]: Starts the mathematical bee game
1. [[`md <directory>`|KS Command md]]: You can make your directory on the root directory.
1. [[`mkfile <file>`|KS Command mkfile]]: You can create your file under any name.
1. [[`mktheme <theme>`|KS Command mktheme]]: Makes a new theme.
1. [[`modinfo <mod>`|KS Command modinfo]]: Gets mod information for specified mod
1. [[`move <source> <target>`|KS Command move]]: Moves the source file to the destination
1. [[`ping <address1> <address2> ...`|KS Command ping]]: Pings addresses.
1. [[`put <file> <URL> [username]`|KS Command put]]: Uploads a file to the URL using a file.
1. [[`rm <directory/file>`|KS Command rm]]: You can remove a directory or file.
1. [[`reboot`|KS Command reboot]]: You can restart your kernel if you have made manual or tool configuration changes for them to be reflected, or if you want to see the boot sequence again.
1. [[`reportbug`|KS Command reportbug]]: Opens a prompt to let you file a bug report.
1. [[`rss [feedlink]`|KS Command rss]]: Opens an RSS shell.
1. [[`savescreen`|KS Command savescreen]]: You can show the screensaver to prevent screen burn-outs.
1. [[`search <regex> <file>`|KS Command search]]: Searches for a specific string in a specific file using regular expressions.
1. [[`searchword <word> <file>`|KS Command searchword]]: Searches for a specific string in a specified file using text.
1. [[`setthemes <theme>`|KS Command setthemes]]: You can set the color set for your kernel, as known as themes.
1. [[`sftp [address]`|KS Command sftp]]: You can transfer files from/to an SFTP server, and interact with the servers.
1. [[`shownotifs`|KS Command shownotifs]]: Shows the notifications.
1. [[`showtd`|KS Command showtd]]: You can show your current time and date, as well as your timezone.
1. [[`showtdzone <timezone/all>`|KS Command showtdzone]]: You can show the time and date of the timezone, or you can show all of the dates and times of the timezones in the current time and date.
1. [[`shutdown`|KS Command shutdown]]: You can shut down your computer (The kernel, not the actual PC)
1. [[`speedpress`|KS Command speedpress]]: Initializes the speedpress game
1. [[`spellbee`|KS Command spellbee]]: Plays the spelling bee game
1. [[`sshell <address>`|KS Command sshell]]: Opens the SSH connection. Press ESC to disconnect when in session.
1. [[`sumfile <algorithm> <file>`|KS Command sumfile]]: Calculates the MD5, SHA1, SHA256, or SHA512 sum of a specific file.
1. [[`sumfiles <algorithm> <directory> [output]`|KS Command sumfiles]]: Calculates the MD5, SHA1, SHA256, or SHA512 sums of the files in the specified directory.
1. [[`sysinfo`|KS Command sysinfo]]: You can show your system information, as well as the kernel settings.
1. [[`unzip <zipfile> [path] [-createdir]`|KS Command unzip]]: Extracts a zip file
1. [[`usermanual`|KS Command usermanual]]: Opens the Kernel Simulator wiki
1. [[`verify <algorithm> <calculatedhash> <hashfile/expectedhash> <file>`|KS Command verify]]: Verifies a file.
1. [[`weather <cityID>`|KS Command weather]]: Gets weather information for a city.
1. [[`wrap <command>`|KS Command wrap]]: Wraps a command
1. [[`zip <zipfile> <path> [-fast/-nocomp] [-nobasedir]`|KS Command zip]]: Makes a zip file
1. [[`zipshell <zipfile>`|KS Command zipshell]]: Opens a ZIP shell to the specified zip file

## Scripting commands

These commands can be used in shell and in scripting, though it works better in scripting.

1. [[`beep <37-32767 Hz> <milliseconds>`|KS Command beep]]: Makes your PC speaker beep in specified n Hz in n ms.
1. [[`cat <file>`|KS Command cat]]: Prints the content of a specific file to console
1. [[`choice <$variable> <answers> <input>`|KS Command choice]]: Makes user choices
1. [[`echo <string>`|KS Command echo]]: Prints written strings
1. [[`input <$variable> <question>`|KS Command input]]: Makes user input
1. [[`set <$variable> <value>`|KS Command set]]: Sets a variable to a specified value.

For more information about every command, see the right pane.