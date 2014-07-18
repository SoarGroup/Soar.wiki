#summary chunk-name-format command documentation
# chunk-name-format

Specify format of the name to use for new chunks.

## Synopsis

        chunk-name-format [-sl] -p [prefix]
        chunk-name-format [-sl] -c [count]

## Options

<table>
  <tr><td>`-s, --short`</td><td>Use the short format for naming chunks</td></tr>
  <tr><td>`-l, --long`</td><td>Use the long format for naming chunks (default)</td></tr>
  <tr><td>`-p, --prefix [given, use `p` as the prefix for naming chunks. Otherwise, return the current prefix. (defaults to _chunk_)</td></tr>
  <tr><td>`-c, --count [c](p]`</td><td>If)`</td><td>If given, set the chunk counter for naming chunks to `c`. Otherwise, return the current value of the chunk counter.</td></tr>
</table>

## Description

The short format for naming newly-created chunks is: 

        <prefix><chunknum>

The long (default) format for naming chunks is:

        <prefix>-<chunknum>*<dc>*<impassetype>*<dcChunknum>

where:
- `prefix` is a user-definable prefix string; `prefix` defaults to *chunk* when unspecified by the user. It many not contain the character `*`,
- `chunknum` is a counter set by `--count` or starting at 1 for the first chunk created,
- `dc` is the number of the decision cycle in which the chunk was formed,
- `impassetype` is one of `tie`, `conflict`, `cfailure`, `snochange`, `opnochange`,
- `dcChunknum` is the number of the chunk within that specific decision cycle.
