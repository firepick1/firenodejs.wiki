### FireStep Command Line Interface (CLI)
The FireStep CLI is built automatically as part of **firenodejs** installation.
The CLI is a standalone serial terminal emulator optimized for 
[FireStep](http://github.com/firepick1/FireStep) interaction.

### Example: Reset FireStep controller
```bash
firestep -r
```

### Example: Send a single command
To identify the FireStep machine:

```bash
firestep -e '{"id":""}'
```

### Example: Issue multiple command in a prompted session

```bash
firestep -p
```

### Example: Run a script
You can put FireStep commands (one command per line) in a file
and feed it to FireStep:

```bash
firestep < startup.json
```

### See Also
For more information:

```bash
firestep --help
```
