## Second-generation KS releases

Because the API was having mixed code of between refactored and unrefactored, we would like to release the second-generation Kernel Simulator to celebrate the end of Alpha stage of this kernel, as well as the new "beta" version of our kernel.

Please note that the API that the second-generation KS has will not be backwards-compatible with the first-generation API, so we urge all mod and screensaver developers to update their mod to fully support second-generation and optionally provide the first-generation version.

Meanwhile, we plan to keep supporting the first generation KS until 2024.

## KS 0.0.20.0 (WIP)

This version is WIP as of 9/1/2021.

### Breaking API changes

This version of KS contains breaking changes as explained here:

#### Unified help system to support every shell (workaround not available yet)

We have unified the help system to support every shell provided in KS. This results in us having to do these changes:

* Breaking changes as of commit 9e7c40c:
  - Removed TextEdit_GetHelp()
  - Removed ZipShell_GetHelp()
  - Removed FTPShowHelp()
  - Removed IMAPShowHelp()
  - Removed RSSShowHelp()
  - Removed SFTPShowHelp()
  - Removed TestShowHelp()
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

### Other changes

1. Removed obsolete commands
2. Updated libraries
3. Fixed incorrect current working directory in (S)FTP's lsl
4. Added new screensavers
4. Many API changes and improvements
5. General improvements and bug fixes