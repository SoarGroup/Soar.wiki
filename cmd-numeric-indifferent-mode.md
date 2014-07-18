#summary numeric-indifferent-mode command documentation
# numeric-indifferent-mode

Select method for combining numeric preferences.

## Synopsis

        numeric-indifferent-mode [-as]

## Options

<table>
  <tr><td>`-a, --avg, --average`</td><td>Use average mode</td></tr>
  <tr><td>`-s, --sum`</td><td>Use sum mode (default)</td></tr>
</table>

## Description

The numeric-indifferent-mode command sets how multiple numeric
indifferent preference values given to an operator are combined into a
single value for use in random selection.

The default procedure is `--sum` which sums all numeric indifferent
preference values given to the operator, defaulting to 0 if none
exist.  The alternative `--avg` mode will average the values, also
defaulting to 0 if none exist.

## See Also

[rl](cmd_rl) [indifferent-selection](cmd_indifferent_selection)