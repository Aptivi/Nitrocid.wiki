## Placeholders

Placeholders in KS is the pre-defined variables for usage with common kernel variables, like the current directory. They're enclosed in these characters `<` and `>`, surrounding the specific placeholder.

Currently, these placeholders can be used:

* `<user>`: Gets the current user name (Ex: joe)
* `<host>`: Gets the current host name
* `<currentdirectory>`: Gets the current directory
* `<currentdirectoryname>`: Gets the current directory name
* `<shortdate>`: Gets the system date in MM/DD/YYYY format (Ex: 12/7/2018)
* `<longdate>`: Gets the system date in `<DayName>`, `<MonthName>` DD, YYYY format (Ex: Friday, December 7, 2018)
* `<shorttime>`: Gets the system time in HH:MM format (Ex: 4:30)
* `<longtime>`: Gets the system time in HH:MM:SS AM/PM format (Ex: 4:30:10 PM)
* `<timezone>`: Gets the system standard time zone (Ex: Egypt Standard Time)
* `<summertimezone>`: Gets the system daylight saving time zone (Ex: Syria Daylight Time)
* `<system>`: Gets the operating system
* `<ftpuser>`: Gets the current FTP user
* `<ftpaddr>`: Gets the current FTP address
* `<mailuser>`: Gets the current mail user or e-mail address
* `<mailaddr>`: Gets the current mail server address
* `<sftpuser>`: Gets the current SFTP user
* `<sftpaddr>`: Gets the current SFTP address
* `<currentftpdirectory>`: Gets the current FTP remote directory
* `<currentftplocaldirectory>`: Gets the current FTP local directory
* `<currentftplocaldirectoryname>`: Gets the current FTP local directory name
* `<currentmaildirectory>`: Gets the current mail directory
* `<currentsftpdirectory>`: Gets the current SFTP remote directory
* `<currentsftplocaldirectory>`: Gets the current SFTP local directory
* `<currentsftplocaldirectoryname>`: Gets the current SFTP local directory name
* `<f:<foregroundcolor>>`: Manipulates with the foreground color
* `<b:<backgroundcolor>>`: Manipulates with the background color
* `<$<variable>>`: Uses the UESH variable