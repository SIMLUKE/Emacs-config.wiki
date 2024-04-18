# The daemon
## What is a daemon ?
A daemon is a program running in the background.
## Why run emacs as a daemon
Emacs in of itself is a fast program to launch, but add 10, 20, 30 packages and the time to launch goes up very fast.

If you use emacs as a single entitie you never leave but if you need to close and open it multiple times it becomes a real time waster.

That is why runing emacs as a deamon and pulling only new frames from the instance is a great time saver !
## How to run emacs as a daemon
It's as simple as :
```bash
emacs --daemon=daemon_name &
```
You can now open new frames of this instance with :
```bash
emacsclient -c -s daemon_name
```
To close a daemon, use :
```bash
eamcsclient -s daemon_name --eval ("kill-emacs")
```
(The daemon name is optionnal)
