## dirs

List the directory stack.

### Synopsis

```
dirs
```

### Description

This command lists the directory stack. Agents can move through a directory
structure by pushing and popping directory names. The dirs command returns the
stack.

The command [pushd](_pushd) places a new "agent current
directory" on top of the directory stack and changes to it. The command
[popd](_popd) removes the directory at the top of the
directory stack and changes to the previous directory which now appears at the
top of the stack.

### See Also

[cd](_cd)
[ls](_ls) [pushd](_pushd)
[popd](_popd) [source](_source)
[pwd](_pwd)
