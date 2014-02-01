ws-session adds session management to window managers with support for adding and removing 'virtual desktops' aka 'workspaces'. This is nothing for people who use the functionality of tags like dwm propagates, because moving one application from one tag to another or having one application on more than one tag results in undefined/untested behaviour. But if you are a  traditional 'virtual desktop' or 'workspace' user ws-session makes it possible to do this two things:
* Save the state of all windows of one workspace and close them.
* Open a saved session on a new workspace.


Why not use one of the existing session managers:

* xsm and all other *-session programs eg xfce-session can only stop _all_ open
  windows at one time.
* KDE has activites. They are working for KDE applications.
* dmtcp cannot save the state of X11 applications.
* Files can change during the 'sleep' of an application. If there is no builtin
  session support this may has to be addressed by the session manager.
* For many applications there is no point in saving the state but it differs from user to user.

ws-session is a small library of BASH functions and a wrapper around every used
application to handle every special case seperately.
Or if an applicaion is not a special case, ws-session saves per default the cmd and cwd of all running applications. There is a blacklist to exclude some applications.


<h3>Using ws-session</h3>

The ws-session executable is the entry point for all session management:

* Bind a key to 'ws-session menu' to create new workspaces.
* Bind a key to 'ws-session close' to close a workspace.
* Run 'ws-session all' before you reboot/poweroff.
* Only applications that are started through a wrapper in the bin folder can be saved.
* With the 'ws-cmd' executable you can start ncurses applications and probably others.
* Applications which are not on the blacklist just get restarted. No state is saved exept the cwd and cmdline.