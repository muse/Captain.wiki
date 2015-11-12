# Captain, the daemon
There's not much to this. The daemon is the main application which contains all
the logic. You can start it like any other shell script.

```
# This requires the script to have executable premissions.
$ ./captain

# This doesn't require any premissions.
$ (ba)sh captain
```

What should be mentioned is that when starting the daemon for the first time,
stdout will prove useful. Everything that went wrong in runtime will be send here.
Every actual crucial error will be send to `~/.config/captain/captain.log`.

An example of runtime `errors`. These aren't actually errors, rather
notifications. They tell you what was not specified, and what will be used
instead.

```
Main: No value for 'title-underline' -> using false
Main: No value for 'title-overline' -> using false
Main: No events specified for 'clock-mouse-middle' -> using none.
Main: No events specified for 'clock-scroll-down' -> using none.
Main: No events specified for 'clock-mouse-right' -> using none.
Main: No events specified for 'title-mouse-middle' -> using none.
Main: No events specified for 'title-scroll-down' -> using none.
Main: No events specified for 'title-mouse-right' -> using none.
Main: No events specified for 'title-mouse-left' -> using none.
Main: No events specified for 'title-scroll-up' -> using none.
```

These however, are actual errors.

```
XGetWindowProperty[_NET_ACTIVE_WINDOW] failed (code=1)
xdo_get_active_window reported an error
```

You probably shouldn't be messing around here much, unless there's something
really wrong. In that case, please make a ticket.
