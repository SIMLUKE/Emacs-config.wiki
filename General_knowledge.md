# General knowledge

## Frames, windows and buffers
Theses 3 are often confused between each others due to their outdated names, here is some information to clear things up

Understanding what each are is critical to understand how they interact
### Frames
Frames are the foundation of emacs, when you open emacs, you technically create a new "frame".
This is relevant for the "daemon" section
### Windows
Windows are the "splits" in frames, you can split your current window in two windows with `ctr-x-3` for example, they can have a single buffer inside them
### Buffers
Buffers are the places where you can write or read text from, for example :
![scratch buffer example](./assets/scratch_buff.png)
This is a buffer that is for reading and writing and that isn't a file
![file buffer example](./assets/file_buff.png)
This is a buffer that is for reading and writing and that is a file

## The emacs deamon
### What is a daemon ?
A daemon is a program running in the background.
### Why run emacs as a daemon
Emacs in of itself is a fast program to launch, but add 10, 20, 30 packages and the time to launch goes up very fast.

If you use emacs as a single entitie you never leave but if you need to close and open it multiple times it becomes a real time waster.

That is why runing emacs as a deamon and pulling only new frames from the instance is a great time saver !
### How to run emacs as a daemon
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

## Copy and pasting in emacs
### How does it work ?
So emacs has a particular way of handling copy and pasting (appart from the keybinds of course).

It stores "killed" (the emacs equivalent to "cut") text inside the "kill ring" and "yanks" from said kill ring it when "pasting".

In emacs everything is a function, and every keybind is bind to a function.

When doing `ctr-w` command: kill-region it cuts the selected text and puts it in the kill ring

When doing `ctr-y` command: yank it copies the last killed text

>[!IMPORTANT]
> Emacs "tty" does not send it's kill ring content to your system's clipboard, as such, you cannot access it !
> This is different from emacs "gui" which does share it's content with your clipboard
> Also, the kill ring is shared between different frames of a single instance
