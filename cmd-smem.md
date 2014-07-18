#summary smem command documentation

# smem

Control the behavior of semantic memory.

## Synopsis

        smem
        smem -e|--enable|--on
        smem -d|--disable|--off
        smem -i|--init
        smem -g|--get <parameter>
        smem -s|--set <parameter> <value>
        smem -S|--stats [<statistic>]
        smem -t|--timers [<timer>]
        smem -a|--add <concept>
        smem -p|--print [<lti>] [<depth>]
        smem -v|--viz [<lti>] [<depth>]
        smem -b|--backup <file name>

## Options

<table>
  <tr><td>`-e, --enable, --on`</td><td>Enable semantic memory.</td></tr>
  <tr><td>`-d, --disable, --off`</td><td>Disable semantic memory.</td></tr>
  <tr><td>`-g, --get`</td><td>Print current parameter setting</td></tr>
  <tr><td>`-s, --set`</td><td>Set parameter value</td></tr>
  <tr><td>`-i, --init`</td><td>Reinitialize ALL memories</td></tr>
  <tr><td>`-S, --stats`</td><td>Print statistic summary or specific statistic</td></tr>
  <tr><td>`-t, --timers`</td><td>Print timer summary or specific statistic</td></tr>
  <tr><td>`-a, --add`</td><td>Add concepts to semantic memory</td></tr>
  <tr><td>`-p, --print`</td><td>Print semantic store in user-readable format</td></tr>
  <tr><td>`-v, --viz`</td><td>Print semantic store in graphviz format</td></tr>
  <tr><td>`-b, --backup`</td><td>Creates a backup of the semantic database on disk</td></tr>
</table>

## Description

The `smem` command changes the behavior of and displays information
about semantic memory.  The command `watch --smem` displays additional
trace information for semantic memory not controlled by this command.

### Parameters

Due to the large number of parameters, the `smem` command uses the
`--get|--set <parameter> <value>` convention rather than individual
switches for each parameter.  Running `smem` without any switches
displays a summary of the parameter settings.

### = Main Parameters =

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`append`</td><td>Controls whether database is overwritten or appended when opening or re-initializing</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`database`</td><td>Database storage method</td><td>`file`, `memory`</td><td>`memory`</td></tr>
  <tr><td>`learning`</td><td>Semantic memory enabled</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`merge`</td><td>Controls how retrievals interact with long-term identifiers in working memory</td><td>`none`, `add`</td><td>`add`</td></tr>
  <tr><td>`mirroring`</td><td>Controls automatic encoding of working-memory changes</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`path`</td><td>Location of database file</td><td>*empty*, *some path*</td><td>*empty*</td></tr>
</table>

The `learning` parameter turns the episodic memory module on or off.
When `learning` is set to `off`, no new episodes are encoded and no
commands put on the epmem link are processed.  This is the same as
using the enable and disable commands. 

The `path` parameter specifies the file system path the database is stored
in.  When `path` is set to a valid file system path and database mode is set to 
file, then the SQLite database is written to that path.  

The append parameter will determine
whether all existing facts stored in a database on disk will be erased
when semantic memory loads. Note that this affects semantic memory re-initialization
also, i.e. if the append setting is off, all semantic facts
stored to disk will be lost when an init-soar is performed. For semantic memory,
append mode is by default on.

Note that changes to database, path and append will not have
an effect until the database is used after an initialization.  This
happens either shortly after launch (on first use) or after a database initialization
command is issued.  To switch databases or database storage types while 
running, set your new parameters and then perform an `smem --init` command.

The `smem --backup` command can be used to make 
a copy of the current state of the database, whether in memory or on
disk. This command will commit all outstanding changes before
initiating the copy.  

For semantic memory to be reinitialized, all
references to long-term identifiers in all of Soar's memories must be
removed.  Consequently,
`smem --init`
will reinitialize episodic, semantic, procedural, and working
memories.  It is equivalent to wiping the semantic store and executing
these commands:

        epmem --close
        excise --all
        init-soar

The `merge` parameter controls how the augmentations of retrieved long-term identifiers (LTIs) interact with an existing LTI in working memory. If the LTI is not in working memory or has no augmentations in working memory, this parameter has no effect. If the augmentation is in working memory and has augmentations, by default (`add`), semantic memory will add any augmentations that augmented the LTI in a retrieved LTI are added to working memory. If the parameter is set to `none` then semantic memory will not augment the LTI. Note this is opposite of the value of the same parameter in episodic memory.

The `mirroring` parameter controls a useful form of automatic encoding. If enabled (`on`), all changes to long-term identifiers (LTIs) in working memory are "mirrored" to semantic memory (assuming the LTI in working memory has at least one augmentation - i.e. no accidental clearing). The `mirrors` statistic is incremented for each LTI that is updated in this way.

### = Activation Parameters =

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`activation-mode`</td><td>Sets the ordering bias for retrievals that match more than one memory</td><td>`recency`, `frequency`, `base-level`</td><td>`recency`</td></tr>
  <tr><td>`activate-on-query`</td><td>Determines if the results of queries should be activated</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`base-decay`</td><td>Sets the decay parameter for base-level activation computation</td><td>`>` 0</td><td>0.5</td></tr>
  <tr><td>`base-update-policy`</td><td>Sets the policy for re-computing base-level activation</td><td>`stable`, `naive`, `incremental`</td><td>`stable`</td></tr>
  <tr><td>`base-incremental-threshes`</td><td>Sets time deltas after which base-level activation is re-computed for old memories</td><td>1, 2, 3, ...</td><td>10</td></tr>
  <tr><td>`thresh`</td><td>Threshold for activation locality</td><td>0, 1, ...</td><td>100</td></tr>
</table>

If `activation-mode` is `base-level`, three parameters control bias values. The `base-decay` parameter sets the free decay parameter in the base-level model. Note that we do implement the (Petrov, 2006) approximation, with a history size set as a compile-time parameter (default=10). The `base-update-policy` sets the frequency with which activation is recomputed. The default, `stable`, only recomputes activation when a memory is referenced (through storage or retrieval). The `naive` setting will update the entire candidate set of memories (defined as those that match the most constraining cue WME) during a retrieval, which has severe performance detriment and should be used for experimentation or those agents that require high-fidelity retrievals. The `incremental` policy updates a constant number of memories, those with last-access ages defined by the `base-incremental-threshes` set.

### = Performance Parameters =

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`cache-size`</td><td>Number of memory pages used in the SQLite cache</td><td>1, 2, ...</td><td>10000</td></tr>
  <tr><td>`lazy-commit`</td><td>Delay writing semantic store changes to file until agent exits</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`optimization`</td><td>Policy for committing data to disk</td><td>`safety`, `performance`</td><td>`performance`</td></tr>
  <tr><td>`page-size`</td><td>Size of each memory page used in the SQLite cache</td><td>1k, 2k, 4k, 8k, 16k, 32k, 64k</td><td>8k</td></tr>
  <tr><td>`timers`</td><td>Timer granularity</td><td>`off`, `one`, `two`, `three`</td><td>`off`</td></tr>
</table>

When the database is stored to disk, the 
`lazy-commit` and `optimization` parameters control how
often cached database changes are written to disk.  These parameters
trade off safety in the case of a program crash with database
performance.  When `optimization` is set to `performance`, the agent
will have an exclusive lock on the database, meaning it cannot be
opened concurrently by another SQLite process such as SQLiteMan.  The
lock can be relinquished by setting the database to memory or another
database and issuing init-soar/`smem --init` or by shutting down
the Soar kernel.

### Statistics

Semantic memory tracks statistics over the lifetime of the agent.
These can be accessed using `smem --stats <statistic>`.  Running
`smem --stats` without a statistic will list the values of all
statistics.  Unlike timers, statistics will always be updated.
Available statistics are:

<table>
  <tr><td>**Name**</td><td>**Label**</td><td>**Description**</td></tr>
  <tr><td>`act_updates`</td><td>Activation Updates</td><td>Number of times memory activation has been calculated</td></tr>
  <tr><td>`db-lib-version`</td><td>SQLite Version</td><td>SQLite library version</td></tr>
  <tr><td>`edges`</td><td>Edges</td><td>Number of edges in the semantic store</td></tr>
  <tr><td>`mem-usage`</td><td>Memory Usage</td><td>Current SQLite memory usage in bytes</td></tr>
  <tr><td>`mem-high`</td><td>Memory Highwater</td><td>High SQLite memory usage watermark in bytes</td></tr>
  <tr><td>`mirrors`</td><td>Mirrors</td><td>Number of LTIs that have been automatically encoded via `mirroring`</td></tr>
  <tr><td>`nodes`</td><td>Nodes</td><td>Number of nodes in the semantic store</td></tr>
  <tr><td>`queries`</td><td>Queries</td><td>Number of times the **query** command has been issued</td></tr>
  <tr><td>`retrieves`</td><td>Retrieves</td><td>Number of times the **retrieve** command has been issued</td></tr>
  <tr><td>`stores`</td><td>Stores</td><td>Number of times the **store** command has been issued</td></tr>
</table>

### Timers

Semantic memory also has a set of internal timers that record the
durations of certain operations.  Because fine-grained timing can
incur runtime costs, semantic memory timers are off by default.
Timers of different levels of detail can be turned on by issuing
`smem --set timers <level>`, 
where the levels can be `off`, `one`, `two`, or `three`, `three` being
most detailed and resulting in all timers being turned on.  Note that
none of the semantic memory statistics nor timing information is
reported by the `stats` command.

All timer values are reported in seconds.

Level one

<table>
  <tr><td>`_total`</td><td>Total smem operations</td></tr>
</table>

Level two

<table>
  <tr><td>`smem_api`</td><td>Agent command validation</td></tr>
  <tr><td>`smem_hash`</td><td>Hashing symbols</td></tr>
  <tr><td>`smem_init`</td><td>Semantic store initialization</td></tr>
  <tr><td>`smem_ncb_retrieval`</td><td>Adding concepts (and children) to working memory</td></tr>
  <tr><td>`smem_query`</td><td>Cue-based queries</td></tr>
  <tr><td>`smem_storage`</td><td>Concept storage</td></tr>
</table>

Level three

<table>
  <tr><td>three_activation</td><td>Recency information maintenance</td></tr>
</table>

### Manual Storage

Concepts can be manually added to the semantic store using the 
`smem --add <concept>`
command.  The format for specifying the concept is similar to that of
adding WMEs to working memory on the RHS of productions.  For example:

        smem --add {
           (<arithmetic> ^add10-facts <a01> <a02> <a03>)
           (<a01> ^digit1 1 ^digit-10 11)
           (<a02> ^digit1 2 ^digit-10 12)
           (<a03> ^digit1 3 ^digit-10 13)
        }

Although not shown here, the common "dot-notation" format used in
writing productions can also be used for this command.  Unlike agent
storage, manual storage is automatically recursive.  Thus, the above
example will add a new concept (represented by the temporary
"arithmetic" variable) with three children.  Each child will be its
own concept with two constant attribute/value pairs.

### Visualization

When debugging agents using semantic memory it is often useful to
inspect the contents of the semantic store.  Running 
`smem --viz [[<depth>](<ltid>])`
will output the concept rooted at `<ltid>` to depth `<depth>` in
graphviz format, including long-term identifier activation levels.  If `<ltid>` is omitted, the entire contents of the semantic store are outputted.  For more information on
this format and visualization tools, see http://www.graphviz.org. The `smem --print` option has the same syntax, but outputs text that is similar to using the `print` command to get the substructure of an identifier in working memory, which is possibly more useful for interactive debugging.

## See Also

[watch](cmd_watch)