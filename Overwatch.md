`!ow`

```
This is used to manage/looking overwatch information per user
# Note this command does nothing, use the subcommands
```

### Subcommands ###

`stats [Member] [Hero]`

```
This is the command used to lookup information for a user
If you do not provide a member, it will lookup your own information
Providing a hero produces hero specific information, as well as basic information
# Note, if you do not provide a member and want to provide a hero, it will attempt to convert the hero to a member
# In other words, if you want to lookup your own information per hero, you need to provide member and hero
```

`add <battletag>`

```
Links the provided battletag to your discord user, so that the stats can be used
# Note discriminators are required, i.e. username#12345 and not just username
```

`(remove|delete)`

```
Unlinks your discord user from the battletag saved
```