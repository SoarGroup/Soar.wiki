#summary save-backtraces command documentation
# save-backtraces

Save trace information to explain chunks and justifications.

## Synopsis

        save-backtraces [-ed]

## Options

<table>
  <tr><td>`-e, --enable, --on`</td><td>Turn explain sysparam on.</td></tr>
  <tr><td>`-d, --disable, --off`</td><td>Turn explain sysparam off.</td></tr>
</table>

## Description

The save-backtraces variable is a toggle that controls whether or not
backtracing information (from chunks and justifications) is saved.

When save-backtraces is set to `off`, backtracing information is not saved and
explanations of the chunks and justifications that are formed can not be
retrieved. When save-backtraces is set to `on`, backtracing information can be
retrieved by using the [explain-backtraces](cmd_explain_backtraces) command. Saving backtracing information may slow down the
execution of your Soar program, but it can be a very useful tool in
understanding how chunks are formed.

## See Also

[explain-backtraces](cmd_explain_backtraces)
