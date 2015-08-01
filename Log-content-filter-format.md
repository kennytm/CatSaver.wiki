The log content filter allows you to omit useless log entries such as those `GC_CONCURRENT` lines. The filter is encoded in [TOML v0.4.0](https://github.com/toml-lang/toml/blob/master/versions/en/toml-v0.4.0.md) format.

Filter entry
------------

```toml
level = "string"
tags = ["string", "array"]
message = 'regex'
source = 'regex'
target = 'regex'
```

Each filter entry has 5 fields with the type specified above. They specify the condition which a log matches the filter. Any omitted field will match everything. 

The `level` field determines the level of the message. It is a string consists of one or more characters V, D, I, W, E and F. For instance `level = "VD"` will filter all Verbose and Debug logs.

The `tags` field determines the list of tags the log should have. 

The `message` field determines the pattern of the filtered message.

The `source` field determines the package name where the log entry comes from. 

The `target` field determines the package name of the process we are collecting logs for.

As an example, the filter

```toml
level = 'D'
tags = ['OpenGLRenderer']
message = '^TextureCache::(get|callback)'
```

will match the log entry

```
D/OpenGLRenderer( 6850): TextureCache::get: create texture(0xb7a40200): name, size, mSize = 1, 1048576, 1048576
^ ^^^^^^^^^^^^^^         ^^^^^^^^^^^^^^^^^
```

Sections
--------

```toml
[[ignore]]
# filter entry

[[ignore]]
# filter entry

#...

[[snatch]]
# filter entry

[[snatch]]
# filter entry

#...
```

The whole filter configuration has two arrays of filter entries: the `[[ignore]]` sections and `[[snatch]]` sections.

When a filter in the `[[ignore]]` sections matches a log entry, the log entry will be ignored and not written to the output file. These sections are used to remove irrelevant logs, such as the notorious `GC_CONCURRENT` logs.

When a filter in the `[[snatch]]` sections matches a log entry, it will be pulled into the target log file, even if the source is a different process. These sections can be used to capture exceptions from a server-client framework, so we get a full picture of why an error happened.