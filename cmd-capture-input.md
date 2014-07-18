#summary capture-input command documentation
# capture-input

Store the input wmes in a file for reloading later.

## Synopsis

        capture-input --open filename [--flush]
        capture-input [--query]
        capture-input --close

## Options

<table>
  <tr><td>`filename`</td><td>Open filename and begin recording input.</td></tr>
  <tr><td>`-o, --open`</td><td>Writes captured input to file overwriting any existing data.</td></tr>
  <tr><td>`-f, --flush`</td><td>Writes input to file as soon as it is encountered instead of storing it in RAM and writing when capturing is turned off.</td></tr>
  <tr><td>`-q, --query`</td><td>Returns open if input capturing is active or closed if capturing is not active.</td></tr>
  <tr><td>`-c, --close`</td><td>Stop capturing input and close the file, writing captured input unless the flush option is given.</td></tr>
</table>

## Description

Save agent commands issued from the input cycle function in a file for
reloading later.

This command may be used to start and stop the recording of input function
commands as created by an external simulation. Commands are recorded decision
cycle by decision cycle. Use the command [replay-input](cmd_replay_input) to replay the sequence.

Note that this command seeds the random number generator and writes the seed to
the capture file.

## See Also

[replay-input](cmd_replay_input)