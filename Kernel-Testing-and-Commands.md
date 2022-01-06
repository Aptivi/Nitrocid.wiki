## What is kernel testing?

Kernel testing is the special feature which lets you interactively test some parts of the kernel. This shell is different from the unit testing, which covers most of the testable APIs.

Currently, it doesn't cover all of the mandatory kernel features, but it will cover everything as soon as possible in the next versions. It also lets you turn debugging on and off, and so the remote debugging feature.

The testing shell provides these commands:

## print

It lets you test the `W()` call to print every text, using the lines and colors that you need.

Usage: `print <Color> <Line> <Message>`

The types of the colors, which are used to display messages colorfully, are located in the ColTypes enumeration found in ColorTools.

## printf

It lets you test the `W()` call to print every text, using the lines and colors that you need. It has an additional feature of variables, but are not parsed yet, so they are parsed as text, but will be fixed in the upcoming release.

Usage: `printf <Color> <Line> <Variable1;Variable2;Variable3;...> <Message>`

## printd

It lets you send any message to the debugger, using `Wdbg()` call. It doesn't provide support for variables unlike `printdf`. It only works if you have enabled the debugger which you can enable by `debug 1`.

Usage: `printd <Message>`

## printdf

It lets you send any message to the debugger, using `Wdbg()` call. It provides support for variables, but are not parsed yet. It only works if you have enabled the debugger which you can enable by `debug 1`.

Usage: `printdf <Variable1;Variable2;Variable3;...> <Message>`

## printsep

It lets you print the separator using any text you want.

Usage: `printsep <Message>`

## printsepf

It lets you print the separator using any text you want with format support.

Usage: `printsepf <Variable1;Variable2;Variable3;...> <Message>`

## printsepcolor

It lets you print the separator using any text you want with color support.

Usage: `printsepcolor <color> <Message>`

## printsepcolorf

It lets you print the separator using any text you want with color and format support.

Usage: `printsepcolorf <color> <Variable1;Variable2;Variable3;...> <Message>`

## testevent

It lets you raise any event. If you have loaded mods, you can use this command for testing event raises.

Usage: `testevent <Event>`

Refer to [[Events for Mod Developers\|Events for Mod Developers]] for the events that can be used in the `<Event>` argument.

## probehw

It lets you probe hardware in the testing session.

## garbage

Enforces garbage collection to free up some RAM.

## panic

It force crashes the kernel using custom exception types, messages, reboot times, etc. It does not provide support for variables.

Usage: `panic <ErrorType> <Reboot> <RebootTime> <Description>`

`<ErrorType>` options:
```
S = Severe
F = Fatal
U = Unrecoverable
D = Double panic
C = Continuable
```
`<RebootTime>` is measured in seconds. It is used if `<Reboot>` is True or 1.

## panicf

It force crashes the kernel using custom exception types, messages, reboot times, etc. It provides support for variables, but are not parsed yet.

Usage: `panic <ErrorType> <Reboot> <RebootTime> <Variable1;Variable2;Variable3;...> <Description>`

## translate

It lets you translate strings that are found in the current language file in the source code from the current source language to the target language, and prints it in the console.

Usage: `translate <Lang> <Message>`

You can find strings inside the text files in the [Resources](https://github.com/EoflaOE/Kernel-Simulator/tree/master/Kernel%20Simulator/Resources) folder.

## places

It lets you parse placeholders in the text without the option of changing color and the newline.

Usage: `places <Message>`

Refer to PlaceParse.vb for the list of placeholders.

## loadmods

It lets you load mods in the testing shell.

Usage: `loadmods`

## stopmods

It lets you stop mods in the testing shell. 

Usage: `stopmods`

## reloadmods

It lets you reload mods in the testing shell. 

Usage: `reloadmods`

## blacklistmod

It lets you blacklist a mod in the testing shell. 

Usage: `blacklistmod <mod>`

## unblacklistmod

It lets you remove a mod from the blacklist in the testing shell. 

Usage: `unblacklistmod <mod>`

## debug

It lets you enable and disable debugging mode. It only enables the local debugging which will write to your home directory. This allows `printd` and `printdf` to function.

Usage: `debug <Enable>`

## rdebug

It lets you enable remote debugger inside the debugging core. This allows users who need to see what's going on in another computer running KS to see its debugging logs. It uses port number `3014` and can be changed.

Usage: `rdebug <Enable>`

## testmd5

It lets you estimate the time taken to encode a specified string on milliseconds using MD5 algorithm.

Usage: `testmd5 <message>`

## testsha1

It lets you estimate the time taken to encode a specified string on milliseconds using SHA1 algorithm.

Usage: `testsha1 <message>`

## testsha256

It lets you estimate the time taken to encode a specified string on milliseconds using SHA256 algorithm.

Usage: `testsha256 <message>`

## testsha384

It lets you estimate the time taken to encode a specified string on milliseconds using SHA384 algorithm.

Usage: `testsha384 <message>`

## testsha512

It lets you estimate the time taken to encode a specified string on milliseconds using SHA512 algorithm.

Usage: `testsha512 <message>`

## testcrc32

It lets you estimate the time taken to encode a specified string on milliseconds using CRC32 algorithm.

Usage: `testcrc32 <message>`

## testregexp

It lets you test the regular expression pattern on a specific string. It prints all matches.

Usage: `testregexp <pattern> <string>`

## colortest

It lets you test the 255 color compatibility.

Usage: `colortest <index>`

## colortruetest

It lets you test the 24-bit color compatibility, assuming that R, G, and B aren't less than 0 or greater than 255.

Usage: `colortruetest <R;G;B>`

## colorwheel

Opens the colorwheel facility to test choosing the color based on the type of color whether it's a 255-color or a true color.

Usage: `colorwheel`

## sendnot

It lets you test the notification system by sending the notification with the specified title and description on a specific priority.

Usage: `sendnot <Priority> <title> <desc>`

## sendnotprog

It lets you test the notification system by sending the notification with the specified title and description on a specific priority with progress support to test the incrementation. It can be set to fail at a specific percentage (0-100).

Usage: `sendnot <Priority> <title> <desc> <failat>`

## dcalend

It lets you render date using different calendar types (one of Gregorian, Hijri, Persian, Saudi-Hijri, Thai-Buddhist)

Usage: `dcalend <CalendType>`

## listcodepages

It lets you list all the available codepages installed on the system.

Usage: `listcodepages`

## lscompilervars

It lets you list all the compiler variables used to build Kernel Simulator.

Usage: `lscompilervars`

## testlistwriterstr

It lets you test the list writer using the String type.

Usage: `testlistwriterstr`

## testlistwriterint

It lets you test the list writer using the Integer type.

Usage: `testlistwriterint`

## testlistwriterchar

It lets you test the list writer using the Char type.

Usage: `testlistwriterchar`

## testdictwriterstr

It lets you test the dictionary writer using the String type.

Usage: `testdictwriterstr`

## testdictwriterint

It lets you test the dictionary writer using the Integer type.

Usage: `testdictwriterint`

## testdictwriterchar

It lets you test the dictionary writer using the Char type.

Usage: `testdictwriterchar`

## lscultures

It lets you test the available cultures installed on the system.

Usage: `lscultures [search]`

## getcustomsaversetting

It lets you get a setting from a custom saver. Load all the mods and screensavers first before using this command.

Usage: `getcustomsaversetting <saver> <setting>`

## setcustomsaversetting

It lets you set a setting from a custom saver. Load all the mods and screensavers first before using this command.

Usage: `setcustomsaversetting <saver> <setting> <value>`

## showtime

Shows the current time

Usage: `showtime`

## showdate

Shows the current date

Usage: `showdate`

## showtd

Shows the current time and date

Usage: `showtd`

## showtimeutc

Shows the current time (UTC)

Usage: `showtimeutc`

## showdateutc

Shows the current date (UTC)

Usage: `showdateutc`

## showtdutc

Shows the current time and date (UTC)

Usage: `showtdutc`

## testtable

Tests the table drawing

Usage: `testtable [margin]`

## checkstring

Checks the specified string if it exists in the localization files found in the resources of KS (found in the language JSON file)

Usage: `checkstring <string>`

## checksettingsentryvars

Checks the settings entry variables to see if it can be accessible using the settings program.

Usage: `checksettingsentryvars`

## checklocallines

Checks the localization files to see if the line numbers in them are all equal.

Usage: `checklocallines`

## checkstrings

Checks the specified strings in a separate text file if they exist in the localization files found in the resources of KS (found in the language JSON file)

Usage: `checkstrings <stringsfile>`

## sleeptook

Checks how many milliseconds (or ticks if started with the `-t` switch) did it really take to sleep.

Usage: `sleeptook [-t] <milliseconds>`

## getlinestyle

Gets the line ending style from text file.

Usage: `getlinestyle <textfile>`

## printfiglet

It lets you test the figlet print to print every text, using the font and colors that you need.

Usage: `printfiglet <Color> <FigletFont> <Message>`

The types of the colors, which are used to display messages colorfully, are located in the ColTypes enumeration found in ColorTools.

## printfigletf

It lets you test the figlet print to print every text, using the font and colors that you need. It has an additional feature of variables.

Usage: `printfigletf <Color> <FigletFont> <Variable1;Variable2;Variable3;...> <Message>`

## help

It lists all the commands and its usages.

Usage: `help [command]`

## exit

It exits the test shell, and starts up the kernel. Exits normally if started up with `testshell`.

Usage: `exit`

## shutdown

It shuts down the system.

Usage: `shutdown`
