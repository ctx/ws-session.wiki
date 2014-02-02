<h3>Dependencies</h3>
Window Manager, one of:
  * herbstluftwm ++ supports saving and reloading the layout
  * bspwm
  * i3
  * wmii
  * or add support for your own: write wm/yourwm.sh

Applications, some of:
  * luakit
  * dwb
  * zathura (zathurarc: set window-title-basename false)
  * (g)vim
  * urxvt
  * mupdf -- currently not working

Helpers, probably most of
  * xprop
  * xdotool
  * bash
  * ls
  * ...

<h3>Installation and Configuration</h3>

* Optain the source.

* Export S_LIB_FOLDER="/path/to/source" if you dont install to /usr/lib/ws-session.
  Replace the paths in this section with the /path/to/source if you didn't install.

* Copy the template /etc/xdb/ws-session/ws-session.rc to
  $HOME/.ws-session.rc. If you have set XDG_CONFIG_HOME as environment
  variable you can copy it to $XDG_CONFIG_HOME/ws-session.
  Adjust your ws-session.rc to your liking.

* Copy or link the executables you like from /etc/xdg/ws-session/bin/* to a folder in your $PATH.

* Configure your applications e.g. in your shellrc:
```bash
sessionpath="$(ws-session -p)"
[[ ! -d $sessionpath ]] && sessionpath="$HOME/."
export HISTFILE="${sessionpath}zsh_history"
export DIRSTACKFILE="${sessionpath}zdirs"
unset sessionpath
alias mutt='/etc/xdg/ws-session/bin/ws-cmd mutt'
```

* Put your own versions of $S_LIB_FOLDER/{app,wm}/* to $S_CONFI_FOLDER/{app,wm}/* if you have new ones or if you want to change the default behaviour of an app or a wm.