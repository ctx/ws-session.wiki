<h3>Dependencies</h3>
  * xprop
  * xdotool
  * bash
  * some programs from https://github.com/ctx/ws-session/wiki/What-should-work

<h3>Installation and Configuration</h3>

1. Optain the source.

2. * Export S_LIB_FOLDER="/path/to/source", if you don't install to /usr/lib/ws-session.
   * In this case you have to replace the paths in this section with the /path/to/source.

3. * Copy the template /etc/xdb/ws-session/ws-session.rc to $HOME/.ws-session.rc.
   * If you have set XDG_CONFIG_HOME as environment variable you can copy it to $XDG_CONFIG_HOME/ws-session.
   * Adjust your ws-session.rc to your liking.

4. Copy or link the executables you like from /etc/xdg/ws-session/bin/* to a folder in your $PATH.

5. Put your own versions of $S_LIB_FOLDER/{app,wm}/* to $S_CONFIG_FOLDER/{app,wm}/* if you have new ones or if you want to change the default behaviour of an app or a wm.

6. Configure your applications. In this example there is a dedicated shell history and dirstack for every session and mutt will be restored:
```bash
sessionpath="$(ws-session -p)/"
[[ -d $sessionpath ]] || sessionpath="$HOME/."
histfile="$(ws-session print S_SHELL_HISTORY | sed 's/^.*=//;s/^ //')"
[[ -n $histfile ]] && export HISTFILE="${sessionpath}$histfile"
dirfile="$(ws-session print S_SELL_DIRS | sed 's/^.*=//;s/^ //')"
[[ -n $dirfile ]] && export DIRSTACKFILE="${sessionpath}$dirfile"
unset sessionpath histfile dirfile
alias mutt='/etc/xdg/ws-session/bin/ws-cmd mutt'
```