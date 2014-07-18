#summary rl command documentation

# rl

Control how numeric indifferent preference values in RL rules are
updated via reinforcement learning.

## Synopsis

        rl -g|--get <parameter>
        rl -s|--set <parameter> <value>
        rl -t|--trace <parameter> <value>
        rl -S|--stats <statistic>

## Options

<table>
  <tr><td>`-g, --get`</td><td>Print current parameter setting</td></tr>
  <tr><td>`-s, --set`</td><td>Set parameter value</td></tr>
  <tr><td>`-t, --trace`</td><td>Print, clear, or init traces</td></tr>
  <tr><td>`-S, --stats`</td><td>Print statistic summary or specific statistic</td></tr>
</table>

## Description

The `rl` command sets parameters and displays information related to
reinforcement learning.  The `print` and `watch` commands display
additional RL related information not covered by this command.

### Parameters

Due to the large number of parameters, the `rl` command uses the
`--get|--set <parameter> <value>` convention rather than individual
switches for each parameter.  Running `rl` without any switches
displays a summary of the parameter settings.

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`chunk-stop`</td><td>If enabled, chunking does not create duplicate RL rules that differ only in numeric-indifferent preference value</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`decay-mode`</td><td>How the learning rate changes over time</td><td>`normal`, `exponential`, `logarithmic`, `delta-bar-delta`</td><td>`normal`</td></tr>
  <tr><td>`discount-rate`</td><td>Temporal discount (gamma)</td><td>`[1`](`0,)`</td><td>0.9</td></tr>
  <tr><td>`eligibility-trace-decay-rate`</td><td>Eligibility trace decay factor (lambda)</td><td>`[1`](`0,)`</td><td>0</td></tr>
  <tr><td>`eligibility-trace-tolerance`</td><td>Smallest eligibility trace value not considered 0</td><td>(0, inf)</td><td>0.001</td></tr>
  <tr><td>`hrl-discount`</td><td>Discounting of RL updates over time in impassed states</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`learning`</td><td>Reinforcement learning enabled</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`learning-rate`</td><td>Learning rate (alpha)</td><td>`[1`](`0,)`</td><td>0.3</td></tr>
  <tr><td>`learning-policy`</td><td>Value update policy</td><td>`sarsa`, `q-learning`</td><td>`sarsa`</td></tr>
  <tr><td>`meta`</td><td>Store rule metadata in header string</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`temporal-discount`</td><td>Discount RL updates over gaps</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`temporal-extension`</td><td>Propagation of RL updates over gaps</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`trace`</td><td>Update the trace</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`update-log-path`</td><td>File to log information about RL rule updates</td><td>`""`, `<filename>`</td><td>`""`</td></tr>
</table>

### = Apoptosis Parameters =

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`apoptosis`</td><td>Automatic excising of productions via base-level decay</td><td>`none`, `chunks`, `rl-chunks`</td><td>`none`</td></tr>
  <tr><td>`apoptosis-decay`</td><td>Base-level decay parameter</td><td>`[1`](`0,)`</td><td>0.5</td></tr>
  <tr><td>`apoptosis-thresh`</td><td>Base-level threshold parameter (negates supplied value)</td><td>(0, inf)</td><td>2</td></tr>
</table>

Apoptosis is a process to automatically excise chunks via the base-level decay model (where rule firings are the activation events).
A value of `chunks` has this apply to any chunk, whereas `rl-chunks` means only chunks that are also RL rules can be forgotten.

### Statistics

Soar tracks some RL statistics over the lifetime of the agent.  These
can be accessed using `rl --stats <statistic>`.  Running `rl --stats`
without a statistic will list the values of all statistics.

<table>
  <tr><td>`update-error`</td><td>Difference between target and current values in last RL update</td></tr>
  <tr><td>`total-reward`</td><td>Total accumulated reward in the last update</td></tr>
  <tr><td>`global-reward`</td><td>Total accumulated reward since agent initialization</td></tr>
</table>

### Delta-Bar-Delta

This is an experimental feature of Soar RL. It based on the work in Richard S. Sutton's paper "Adapting Bias by Gradient Descent: An Incremental Version of Delta-Bar-Delta", available online at http://webdocs.cs.ualberta.ca/~sutton/papers/sutton-92a.pdf.

Delta Bar Delta (DBD) is implemented in Soar RL as a decay mode. It changes the way all the rules in the eligibility trace get their values updated. In order to implement this, the agent gets an additional learning parameter "meta-learning-rate" and each rule gets two additional decay parameters: beta and h. The meta learning rate is set manually; the per-rule features are handles automatically by the DBD algorithm. The key idea is that the meta parameters keep track of how much a rule's RL value has been updated recently, and if a rule gets updates in the same direction multiple times in a row then subsequent updates in the same direction will have more effect. So DBD acts sort of like momentum for the learning rate.

To enable DBD, use "rl --set decay-mode delta-bar-delta". To change the meta learning rate, use e.g. "rl --set meta-learning-rate 0.1". When you execute "rl", under the Experimental section you'll see the current settings for decay-mode and meta-learning-rate. Also, if a rule gets printed concisely (e.g. by executing "p"), and the rule is an RL rule, and the decay mode is set to delta-bar-delta, then instead of printing the rule name followed by the update count and the RL value, it will print the rule name, beta, h, update count, and RL value.

Note that DBD is a different feature than "meta". Meta determines whether metadata about a production is stored in its header string. If meta is on and DBD is on, then each rule's beta and h values will be stored in the header string in addition to the update count, so you can print out the rule, source it later and that metadata about the rule will still be in place.

### RL Update Logging

Sets a path to a file that Soar RL will write to whenever a production's RL value gets updated. This can be useful for logging these updates without having to capture all of Soar's output and parse it for these updates. Enable with e.g. "rl --set update-log-path rl_log.txt". Disable with <rl --set update-log-path ""> - that is, use the empty string "" as the log path. The current log path appears under the experimental section when you execute "rl".

### RL Trace

If "rl --set trace on" has been called, then proposed operators will be recorded in the trace for all goal levels. Along with operator names and other attribute-value pairs, transition probabilities derived from their numeric preferences are recorded.

Legal arguments following "rl -t" or "rl --trace" are as follows:

<table>
  <tr><td>`print`</td><td>Print the trace for the top state.</td></tr>
  <tr><td>`clear`</td><td>Erase the traces for all goal levels.</td></tr>
  <tr><td>`init`</td><td>Restart recording from the beginning of the traces for all goal levels.</td></tr>
</table>

These may be followed by an optional numeric argument specifying a specific goal level to print, clear, or init. "rl -t init" is called automatically whenever Soar is reinitialized. However, "rl -t clear" is never called automatically.

The format in which the trace is printed is designed to be used by the program dot, as part of the <a href="http://www.graphviz.org/">Graphviz</a> suite. The command "ctf rl.dot rl -t" will print the trace for the top state to the file "rl.dot". (The default behavior for "rl -t" is to print the trace for the top state.)

Here are some sample dot invocations for the top state:

<table>
  <tr><td>`dot -Tps rl.dot -o rl.ps`</td><td>`ps2pdf rl.ps`</td><td>Generate a .ps file and convert it to .pdf.</td></tr>
  <tr><td>`dot -Tsvg rl.dot -o rl.svg`</td><td>`inkscape -f rl.svg -A rl.pdf`</td><td>Generate a .svg file and convert it to .pdf.</td></tr>
</table>

The .svg format works better for large traces.

## See Also

[excise](cmd_excise) [print](cmd_print) [watch](cmd_watch)