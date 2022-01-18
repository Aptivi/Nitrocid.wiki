## Second-generation KS releases

Because the API was having mixed code of between refactored and unrefactored, we would like to release the second-generation Kernel Simulator to celebrate the end of Alpha stage of this kernel, as well as the new "beta" version of our kernel.

Please note that the API that the second-generation KS has will not be backwards-compatible with the first-generation API, so we urge all mod and screensaver developers to update their mod to fully support second-generation and optionally provide the first-generation version.

Meanwhile, we plan to keep supporting the first generation KS until 2024.

## KS 0.0.20.0 (WIP)

This version is WIP as of 9/1/2021.

### Breaking API changes

This version of KS contains breaking changes as explained here:

#### Unified help system to support every shell

We have unified the help system to support every shell provided in KS. This results in us having to do these changes:

* Breaking changes as of commit 9e7c40c:
  - Removed TextEdit_GetHelp()
  - Removed ZipShell_GetHelp()
  - Removed FTPShowHelp()
  - Removed IMAPShowHelp()
  - Removed RSSShowHelp()
  - Removed SFTPShowHelp()
  - Removed TestShowHelp()
  - Removed RDebugShowHelp()
  - Changed constructor of CommandInfo to allow help usage writing

#### Improved naming of injected commands

During the re-write of kernel argument parser, we've done these changes:

* Breaking changes as of commit 9dab7dae:
  - Replaced argcommands and argcmds() with InjectedCommands() in public API

#### Prefixed the FTP shell variables with "Ftp"

We needed to reduce the ambiguity of the FTP shell variables to minimize the risk of bugs, so we have prefixed these variables:

* Affected variables:
  - connected -> FtpConnected
  - initialized -> FtpInitialized
  - currDirect -> FtpCurrentDirectory
  - currentremoteDir -> FtpCurrentRemoteDir
  - user -> FtpUser
  - pass -> FtpPass
  - strcmd -> FtpCommand

#### Relocated Client(S)FTP to their Shell.vb files

- Moved ClientSFTP from SFTPGetCommand.vb to SFTPShell.vb
- Moved ClientFTP from FTPGetCommand.vb to FTPShell.vb

#### Reworked on how to create notifications

- NotifyCreate made obsolete
- Notification class moved to its individual file (`Notifications.Notification` moved to `Notification` for upcoming namespace changes)

#### Made getting kernel paths more secure

paths() used to store all the kernel paths, but it was implemented insecurely, so we decided to replace it with something more secure.

* Affected variables:
  - paths() replaced with GetKernelPath and GetOtherPath

#### Debug now uses the DebugLevel enumerator

We no longer use Chars to indicate the debug level. Instead, we provide the DebugLevel enumerator to accurately represent debug levels that are available.

* Affected functions:
  - Wdbg(), WdbgConditional(), and WdbgDeviecesOnly() now take a DebugLevel enum value instead of char

#### Rewritten command handler

As we're moving to the second generation, many API changes needed to be done, so we've rewritten the command parser to divide the command codes into their separate code files.

* Affected functions:
  - ExecuteCommand() from FTPGetCommand has been removed
  - ExecuteCommand() from SFTPGetCommand has been removed

* Affected variables:
  - CommandBase has been implemented. Just pass `null` to it from now in mods.
  - Moved `*CommandThread` thread vars to `ShellStartThreads`. Consider publicizing it later.

#### Moved IsOn* to PlatformDetector

This is a breaking change for platform detection functions. We've moved them to PlatformDetector.

#### Split ICustomSaver to separate codefile

You can now reference the ICustomSaver within the KS namespace.

#### Renamed variables in public API

This renames some of the variables to something more meaningful, and, optionally, honors the Camel-Case standards.

- defSaverName -> DefSaverName
- CSvrdb -> CustomSavers
- finalSaver -> FinalSaver
- ScrnSvrdb -> Screensavers
- colorTemplates -> ColorTemplates
- setRootPasswd -> SetRootPassword
- RootPasswd -> RootPassword
- maintenance -> Maintenance
- argsOnBoot -> ArgsOnBoot
- clsOnLogin -> ClearOnLogin
- showMOTD -> ShowMOTD
- simHelp -> SimHelp
- slotProbe -> SlotProbe
- CornerTD -> CornerTimeDate
- instanceChecked -> InstanceChecked
- HName -> HostName
- currentLang -> CurrentLanguage
- dbgWriter -> DebugWriter
- dbgStackTraces -> DebugStackTraces
- ftpsite -> FtpSite
- ftpexit -> FtpExit
- dbgConns -> DebugConnections
- sftpsite -> SFTPSite
- sftpexit -> SFTPExit
- DRetries -> DownloadRetries
- URetries -> UploadRetries
- modcmnds -> ModCommands

#### Made some cleanups regarding MOTD parser

As part of the clean-up process, we've removed MOTDStreamR and MOTDStreamW as accidental public API variables.

* Affected variables:
  - Removed MOTDStreamR
  - Removed MOTDStreamW
  - Renamed ReadMOTDFromFile to ReadMOTD

#### Split GetConnectionInfo

This splits GetConnectionInfo into two separate functions:

* New functions:
  - GetConnectionInfo (added AuthMethods argument)
  - PromptConnectionInfo

This renames GetConnectionInfo to PromptConnectionInfo.

#### Changed how mail listing works

Using StringBuilder to make lists in MailListMessages is disgusting enough to warrant a change.

#### Changed how reading contents API works

Moved the original logic to PrintContents(), causing ReadContents() to consist of a function with the return type of String() that contains the file contents.

* Affected functions:
  - ReadContents()

* New functions:
  - PrintContents() + two overloads

#### Removed NotifyCreate()

The removal of NotifyCreate() is needed because it mimics the constructor, which is unnecessary. We've already made the constructor of the Notification class, and we thought that it's necessary to remove NotifyCreate().

* Affected functions:
  - NotifyCreate()

#### Split the theme-related tools from ColorTools

* Affected functions:
  - ApplyThemeFromResources
  - ApplyThemeFromFile
  - SetColors (theme overload) -> SetColorsTheme
  - ColorTemplates -> Themes

#### Implemented help helpers for commands and args

We saw that providing hard-coded extra help wasn't a good idea, so why not make "help helpers" and get rid of hardcoded and irrelevant varibles once and for all?

But, the "help helpers" aren't on their appropriate interfaces, because, on CommandInfo and ArgumentInfo, the default was null.

* Affected classes:
  - ArgumentInfo
  - CommandInfo

#### Enumerized the reasons for the three events

This makes it easier to distinguish the reasons. It has been set accordingly so that they could be combined.

* Affected events:
  - LoginError
  - ThemeSetError
  - ColorSetError

#### Split the custom screensaver code

All the functions and variables which define the custom screensaver code are affected by this change. Compiler-related functions are moved to CustomSaverCompiler, while the tools are moved to CustomSaverTools.

#### Moved few variables regarding mods

This is to split a few variables from ModParser.

* Affected variables:
  - All mod definitions, like ModDefs, TestModDefs, and so on are moved to HelpSystem.
  - Scripts dictionary has been moved to ModManager
  - IScript moved from ModParser to its individual file

#### Renamed ScreensaverInfo for relevancy

This name was misleading as it only has Screensaver, so you may think that it was a class meant for normal screensavers when it's really for custom screensavers. It's been renamed to CustomSaverInfo.

#### Cleaned some flags up

We see that making StopPanicAndGoToDoublePanic and InstanceChecked flags exposed to the public API (mods) is meaningless, so we've demoted these two to KernelTools as a friend. P/Invokes, if any, are moved to the top of KernelTools.

#### Implemented HelpUsages() to replace HelpUsage

This gives a better support for commands with multiple usages.

#### Unified the overloads for writing functions

##### Reasons

It has been recently reported that a single-lettered function or sub is not a good way to describe writing your text into the console or even doing anything. For example, if you're going to make a function that adds the two numbers from the two variables and returns the result, you're not going to name that function "A," because, while it provides the shortcut to this function, it also creates problems, especially if you no longer understood what that function did or even meant for. The problem grows even worse when you decided to leave that function undocumented because you would like "to be the only person that can understand it and nobody else." It also may pose confusions, because what if "A" is meant by "AllNumbers," "AddNumbers," "AddTwoNumbers," or, obviously, "Addition?"

Moreover, there was a need to overload all the writing functions by renaming their names to their appropriate "Write" functions so that we wouldn't have to use the separate functions for their colored versions. However, if it was bound to cause problems in later commits, we'll revert this change.

##### Actions

Your mods might break if any of them uses the console writing functions from KS, so change all the `W()` instances to `Write()` and remove any "C" or "C16" suffixes.

##### Side Effects

When writing such functions, you'll discover that the arguments parsing is stricter than the previous, due to how we've implemented the message argument. Make explicit casts while we're testing the new overloads to make sure that everything is the same as before.

#### Actually removed AliasType

It's basically a carbon-copy of ShellCommandType

#### Reworked on the fetch kernel update API

Affected functions:

- FetchKernelUpdates() has its return value changed to its dedicated class, KernelUpdate

#### Removed the RGB class

The RGB class was obsolete because the Color class does its job properly.

#### Removed unnecessary OtherPath and its Get function

This kind of path was unnecessary.

#### Reworked on how to use the Color class

All of the kernel color variables will now use the Color type instead of a string. This ensures easier usage of such variables.

However, things will break if your mods still use the old traditional way of how to use such variables.

#### Increased security of the "scripts" variable

We have made the above variable private so that no mod can modify it for malicious purposes.

#### [G|S]etConfig* functions and subs are now obsolete

They are just derivatives of the already existing SetValue, GetValue, and GetPropertyValueInVariable with slight changes. Trying to avoid code repeats by warning.

This will give mod devs a chance to move to the FieldManager versions before being removed in early cycles of RC2.

#### Made IShell and shell stacks to handle shells

This removes all kinds of InitializeShell() in all the shell common files to reduce confusion. Adjustments will be made to finish the implementation.

#### Cleaned up GetLine() so strcommand is first

It feels that ArgsMode was only used for one purpose, and it felt so unnecessary that it shouldn't have been implemented in the first place.

#### Renamed ShellCommandType to ShellType

It was used for many purposes other than the commands.

#### Moved all the GetLine() for shells to the master GetLine()

This removes all the GetLine specially crafted for the shells, because they're just repeated code taken from the master GetLine().

#### Moved GetTerminalEmulator() to ConsoleExtensions

It's now part of the console extensions module, because it doesn't change how the kernel works.

### Other changes

1. High customization
2. Added new commands
3. Added new screensavers
4. Added new languages
5. Added new themes
5. Added notification borders
6. Added manual page viewer for mods
7. Added UTC support
8. Added mod blacklist support
9. Added reference support for custom screensavers (codefiles only)
10. Added support for POP3 (experimental)
11. Added switches for commands
12. Updated libraries
13. Updated the icon for Chocolatey installations
14. Changed mail command name from `lsmail` to `mail` for relevancy
15. Removed obsolete commands
16. Removed AptErrorSim and HackUserFromAD screensavers
17. Fixed incorrect current working directory in (S)FTP's lsl
18. Fixed kernel continuing to boot even if argument/hardware probe code failed
19. Fixed some RSS feeds causing RSS feed parser to fail
20. Many API changes and improvements
21. General improvements and bug fixes
22. And many surprises...