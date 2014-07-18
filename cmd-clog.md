#summary clog command documentation
# clog

Record all user-interface input and output to a file.

## Synopsis

        clog -[Ae] filename
        clog -a string
        clog [-cdoq]

## Options

<table>
  <tr><td>`filename`</td><td>Open filename and begin logging.</td></tr>
  <tr><td>`-c, --close, -o, --off, -d, --disable`</td><td>Stop logging, close the file.</td></tr>
  <tr><td>`-a, --add string`</td><td>Add the given string to the open log file.</td></tr>
  <tr><td>`-q, --query`</td><td>Returns open if logging is active or closed if logging is not active.</td></tr>
  <tr><td>`-A, --append, -e, --existing`</td><td>Opens existing log file named `filename` and logging is added at the end of the file.</td></tr>
</table>

## Description

The `clog` command allows users to save all user-interface input and output to
a file. When Soar is logging to a file, everything typed by the user and
everything printed by Soar is written to the file (in addition to the screen).

Invoke `clog` with no arguments (or with `-q`) to query the current logging
status. Pass a filename to start logging to that file (relative to the command
line interface's home directory). Use the `close` option to stop logging.

## Examples

To initiate logging and place the record in foo.log:

        clog foo.log

To append log data to an existing foo.log file:

        clog -A foo.log

To terminate logging and close the open log file:

        clog -c

## Known Issues

Does not log everything when structured output is selected.

## See also

[command-to-file](cmd_command_to_file)
