You'll find a description of the included applications here.

This will be added with [EFI-15](https://github.com/rinusser/UEFIStarter/issues/15).

## Common

All applications support command-line parameters. The `-help` argument is always available, it shows the application's
help screen and quits, for example:

    FS0:\> helloworld -help
    Greetings, non-spherical habitation rock!
    General options:
      -help    This text

    Logging options:
      -trace   Set log threshold to TRACE
      -debug   Set log threshold to DEBUG
      -info    Set log threshold to INFO
      -warn    Set log threshold to WARN
      -error   Set log threshold to ERROR
      -no-log  Disable logging

    Group 1:
      -bool            boolean parameter
      -dbl <decimal>   double parameter [default: 0.66]

    Group 2:
      -int <integer>  integer parameter [default: 2]

The application and library code emits log entries at various levels, the log verbosity can be set with any of the
"Logging options" listed above.

Applications may support custom command-line arguments of any of 4 types: boolean, integer, decimal or string. All but
the boolean type require a value after the argument name, for example (output trimmed):

    FS0:\> helloworld -bool -dbl 67.89
    effective argument values after defaults:
      -bool: 1
      -dbl:  67.89
      -int:  2

