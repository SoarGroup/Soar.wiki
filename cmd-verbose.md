#summary verbose command documentation
# verbose

Control detailed information printed as Soar runs.

## Synopsis

        verbose [-ed]

## Options

<table>
  <tr><td>`-d, --disable, --off`</td><td>Turn verbosity off. (default)</td></tr>
  <tr><td>`-e, --enable, --on`</td><td>Turn verbosity on.</td></tr>
</table>

## Description

The verbose command enables tracing of a number of low-level Soar execution
details during a run. The details printed by verbose are usually only valuable
to developers debugging Soar implementation details.  Invoke with no arguments
to query the current setting.

## See Also

[watch](cmd_watch)
