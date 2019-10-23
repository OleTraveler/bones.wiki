```
[error] /Users/tstevens/workspace/bones/examples/test-schemas/src/main/scala/com/bones/schemas/SumTypeExample.scala:67:46: not found: value x$13
[error]       kvp("medium", MusicMedium.bonesSchema) ::
[error]                                              ^
[error] /Users/tstevens/workspace/bones/examples/test-schemas/src/main/scala/com/bones/schemas/SumTypeExample.scala:66:39: not found: value x$14
[error]       kvp("artist", string(sv.words)) ::
```

I thought I did a clean and recompile and didn't think that worked.  I ended up commenting these out and then removed the comments and that worked for some reason.