#summary echo-commands command documentation
# echo-commands

Set whether or not commands are echoed to other connected debuggers.

## Synopsis

        echo-commands [-yn]

## Options

<table>
  <tr><td>`-n, --no`</td><td>Do not echo commands.</td></tr>
  <tr><td>`-y, --yes`</td><td>Do echo commands.</td></tr>
</table>

## Description

Setting this on will echo typed commands to other connected debuggers.
Otherwise, the output is displayed without the initiating command, and this can
be confusing.
