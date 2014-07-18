#summary pwatch command documentation
# pwatch

Trace firings and retractions of specific productions.

## Synopsis

        pwatch [-d|e] [production name]

### Default Aliases

<table>
  <tr><td>`pw`</td><td>`pwatch`</td></tr>
</table>

## Options

<table>
  <tr><td>`-d, --disable, --off`</td><td>Turn production watching off for the specified production. If no production is specified, turn production watching off for all productions.</td></tr>
  <tr><td>`-e, --enable, --on`</td><td>Turn production watching on for the specified production. The use of this flag is optional, so this is pwatch's default behavior. If no production is specified, all productions currently being watched are listed.</td></tr>
  <tr><td>`production name`</td><td>The name of the production to watch.</td></tr>
</table>

## Description

The pwatch command enables and disables the tracing of the firings and
retractions of individual productions. This is a companion command to
[watch](cmd_watch), which cannot specify individual productions
by name.

With no arguments, pwatch lists the productions currently being traced. With
one production-name argument, pwatch enables tracing the production; `--enable`
can be explicitly stated, but it is the default action.

If `--disable` is specified followed by a production-name, tracing is turned
off for the production. When no production-name is specified, `--enable` lists
all productions currently being traced, and `--disable` disables tracing of all
productions.

Note that pwatch now only takes one production per command. Use multiple times
to watch multiple functions.

## See Also

[watch](cmd_watch)
