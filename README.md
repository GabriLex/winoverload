WINOVERLOAD

Causes lags and potentially Crash/BSOD

⚠️ WARNING: POTENTIALLY DANGEROUS SCRIPT
========================================

This script scans the entire C: drive and simultaneously launches
all executable files found. May cause severe system instability.


FILE NAME: overloadpc.bat


DESCRIPTION
-----------
Performs a recursive search on C:\ and launches in parallel all files
with specified extensions, without waiting for each process to complete.

EXTENSIONS SCANNED:
.exe .msi .bat .com .scr .cmd .ps1 .vbs .wsf .url .pif
.docm .xlsm .pptm .cpl .pdf


HOW IT WORKS
------------
1. Sets RunAsInvoker to avoid administrator privilege requests
2. Excludes the script itself to prevent infinite loops
3. Skips protected system folders:
   - \Windows\
   - \ProgramData\
   - \System Volume Information\
   - \$Recycle.Bin\
4. Launches each file in background using start /B
5. Does not wait for processes to terminate


SYSTEM IMPACT
-------------
- CPU Load: can reach 100% on all cores
- RAM: high memory consumption from multiple processes
- Disk: intensive I/O during scanning and launching
- Stability: high risk of freeze or crash


IMPLEMENTED SAFETY MEASURES
---------------------------
- Automatic exclusion of the script itself
- Filter for critical system folders
- Execution without administrator privileges


RESIDUAL RISKS
--------------
- Malware execution - Launches any executable file found
- System overload - May cause BSOD (Blue Screen of Death)
- Data loss - If files that modify the system are launched
- Macro activation - Launches Office documents with potentially malicious macros


REQUIREMENTS
------------
- Windows operating system
- Read permissions on C: drive
- Sufficient system resources (not guaranteed)


USAGE
-----
Open command prompt and run:

    overloadpc.bat

Press any key when finished to close the window.


NOTES
-----
- The script does not provide feedback on the status of launched processes
- Processes launched by the script cannot be stopped in a controlled manner
- Execution may take several minutes on large drives


CUSTOMIZATION
-------------
To modify the extensions being searched, update the line:

    for /r "C:\" %%f in (*.exe *.msi ...) do (

To change the scan path, replace "C:\" with another directory.


HOW TO STOP THE SCRIPT
----------------------
Press Ctrl+C in the command prompt window.


FINAL NOTE
----------
FOR EDUCATIONAL/DEMONSTRATION PURPOSES ONLY.
Execute only in controlled test environments and on virtual machines.

If issues occur, the system may become unresponsive.
Restart the PC by holding down the power button.
