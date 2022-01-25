## Second-generation KS releases

Because the API was having mixed code of between refactored and unrefactored, we would like to release the second-generation Kernel Simulator to celebrate the end of Alpha stage of this kernel, as well as the new "beta" version of our kernel.

Please note that the API that the second-generation KS has will not be backwards-compatible with the first-generation API, so we urge all mod and screensaver developers to update their mod to fully support second-generation and optionally provide the first-generation version, following the [[compatibility notes|Compatibility Notes for Second Generation KS]].

Meanwhile, we plan to keep supporting the first generation KS until 2024.

## KS 0.0.20.0 (WIP)

This version is WIP as of 9/1/2021.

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