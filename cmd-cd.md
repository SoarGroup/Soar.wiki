#summary cd command documentation
# cd

Change directory.

## Synopsis

        cd [directory]

### Default Aliases

<table>
  <tr><td>`chdir`</td><td>`cd`</td></tr>
</table>

## Options

<table>
  <tr><td>`directory`</td><td>The directory to change to, can be relative or full path.</td></tr>
</table>

## Description

Change the current working directory. If run with no arguments, returns to the
directory that the command line interface was started in, often referred to as
the *home* directory.

## Examples

To move to the relative directory named `../home/soar/agents`:

        cd ../home/soar/agents

## See Also

[dirs](cmd_dirs) [ls](cmd_ls) [pushd](cmd_pushd) [popd](cmd_popd) [source](cmd_source) [pwd](cmd_pwd)