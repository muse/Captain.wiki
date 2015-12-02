# Captain, the daemon
There's not much to this. The daemon is the main application which contains all
the logic. You can start it like any other shell script.

```
# This requires the script to have executable premissions.
$ ./captain

# This doesn't require any premissions.
$ (ba)sh captain
```

What should be mentioned is that stdout will prove useful. Everything that went
wrong in runtime will be send here. Every actual crucial error will be send to
`~/.config/captain/captain.log`. When Captain is done loading, it will display a
box that gives some feedback to the user.

```
===== ===== ===== ===== ===== =====
Tue  1 Dec 13:20:16 CET 2015 - mvdw

We found 8 scripts, we loaded roughly 3 of them.

You can limit the output visible by filtering it with 'grep'.
If you want the corrections to be saved, pipe them to the log.

If you're still confused, remember that the wiki exists: https://github.com/muse/Captain/wiki
===== ===== ===== ===== ===== =====
```

An example of runtime `errors`. These aren't actually errors, rather
notifications. They tell you what was not specified, and what will be used
instead.

```
No value for 'title-underline' -> using false
No value for 'title-overline' -> using false
No events specified for 'clock-mouse-middle' -> using none.
No events specified for 'clock-scroll-down' -> using none.
No events specified for 'clock-mouse-right' -> using none.
No events specified for 'title-mouse-middle' -> using none.
No events specified for 'title-scroll-down' -> using none.
No events specified for 'title-mouse-right' -> using none.
No events specified for 'title-mouse-left' -> using none.
No events specified for 'title-scroll-up' -> using none.
```

These however, are actual errors.

```
XGetWindowProperty[_NET_ACTIVE_WINDOW] failed (code=1)
xdo_get_active_window reported an error
```

You probably shouldn't be messing around here much, unless there's something
really wrong. In that case, please make a ticket.
