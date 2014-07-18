#summary command-to-file command documentation
# command-to-file

Dump the printed output and results of a command to a file.

## Synopsis

        command-to-file [-a] filename command [args]

## Options

<table>
  <tr><td>`-a, --append`</td><td>Append if file exists.</td></tr>
  <tr><td>`filename`</td><td>The file to log the results of the command to</td></tr>
  <tr><td>`command`</td><td>The command to log</td></tr>
  <tr><td>`args`</td><td>Arguments for command</td></tr>
</table>

## Description

This command logs a single command. It is almost equivalent to opening a log
using [clog](cmd_clog), running the command, then closing the
log, the only difference is that input isn't recorded.

Running this command while a log is open is an error. There is currently not
support for multiple logs in the command line interface, and this would be an
instance of multiple logs.

This command echos output both to the screen and to a file, just like clog.

## See also

[clog](cmd_clog)
