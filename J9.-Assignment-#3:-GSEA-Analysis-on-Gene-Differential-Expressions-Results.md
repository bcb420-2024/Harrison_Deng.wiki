# The General Outline of Steps

# The Large Problems and Solutions

1. Cytoscape wouldn't launch despite installation giving no errors.

- This was actually a fairly troublesome issue. I ended up finding multiple online discussions regarding similar problems ("[Why does Cytoscape not launch for most users on a Windows system?](https://stackoverflow.com/questions/77076765/why-does-cytoscape-not-launch-for-most-users-on-a-windows-system)" and "[Cytoscape does not run on Windows 11](https://stackoverflow.com/questions/75228796/cytoscape-does-not-run-on-windows-11)" for example).

- The solution for me was less of a solution and more of a work around where going to the install directory of Cytoscape in the `program files` of windows and run the included batch command line file (`.bat` file).

2. GSEA generates paths that may be invalid on Windows when run via command line on another computer (server instance).

- GSEA seems to utilize a lot of symbols in the results folder, fine for a human to read still, but Windows and Linux seems to have different requirements, and specifically, Linux's requirements for paths seem less strict. It may also have been a file name length as some GSEA files were quite long (see [Windows 10 "Enable NTFS long paths policy" option missing](https://superuser.com/questions/1119883/windows-10-enable-ntfs-long-paths-policy-option-missing)).

- I sort of cheated in that I never solved the problem programmatically or changed any Windows restrictions. I instead opted to simply use Windows Subsystems for Linux (WSL) and run whatever local analysis on the GSEA product I needed there.