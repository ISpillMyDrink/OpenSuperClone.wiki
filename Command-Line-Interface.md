# Command Line Interface

To run OpenSuperClone in interactive CLI mode, use the following command:

```Bash
$ sudo opensuperclone --tool
```

This will run the program in interactive mode. The exact options and available commands depend on the OpenSuperClone build.

For command-line variables and OSCScript commands, see [[Script Reference]]. Scripts are selected from the OpenSuperClone script directory or by the path accepted by the current build; inspect the installed `oscscripts` directory for the scripts available on the host. The script can receive variables from the command line, and `variablecheck` can be used to distinguish values supplied by the caller from values created in the script.
