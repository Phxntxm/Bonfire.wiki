`!(strawpoll|strawpolls|poll|polls)`

```
Provides all currently "running" strawpolls on this server
```

### Subcommands ###

`(create|setup|add) <title> <options>`

```
This command is used to setup a new strawpoll
The format needs to be: poll create "title here" all options here
Options need to be separated by using either one ` around each option
Or use a code block (3 ` around the options), each option on it's own line
```

`(remove|delete|stop) <poll_id>`

```
Removes the poll from this server's list of polls, based on the ID provided
If no ID is provided, a list of the poll's will be printed
```