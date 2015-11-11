# Captain.d, the treasure chest
The treasure chest contains all the display scripts. You can create scripts with
simplicity in mind. You only need to care for what is being send to stdout, and
not about the `while :; do` or the `sleep 1`.

## Naming
We'll quickly explain how to add a few scripts. You should first of all think of
logical naming conventions. You'll be using the filename as the section in the
rc file. It makes sense to call a script display the time: `clock` and not
'testfile334'. Secondly, the files don't need an extension. You want to be using
`clock` and not `clock.sh`. The downside to this is that some editors won't
automatically detect the filetype this way, and thus don't show the correct
syntax highglighting. You can prevent this by adding a shebang to the top of the
file `#!/usr/bin/env bash` or for vim, add `# vim: ft=sh`.

## New
Adding a new script is really easy, we already know about the naming conventions
so we'll add one named `clock`.

```
$ <editor> /path/to/captain.d/clock
```

We'll want to add the recommended snippet of code here.

```
#!/usr/bin/env bash
```

Now, to actually display the time. We'll be using `date`. You can display a lot
more with this, and nicely format it. If you want to learn more about the date
binary type `$ man date`.

```
date "+%I:%M %p" # This will display as 'HH:MM PM/AM'.
```

Save the file and that's it. You're almost done already, this was the difficult
part. You can learn how to display it [[here|Captainrc.md]].

## Delete
You can decide to either **delete** the script, or choose not to display it. If
you only want to temporary disable the script, I recommend checking out the
[[captainrc|Captainrc.md]] section. If you actually want to delete the script,
simply remove it.

```
$ rm /path/to/captain.d/clock
```


