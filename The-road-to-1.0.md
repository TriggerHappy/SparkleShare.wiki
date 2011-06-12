### Backend
* **DONE** Allow different backends
* Allow plugins for various hosting services
* Support a new backend that focuses more on space efficiency instead of history (SFTP/Unison/rsync/git-annex to be decided)
* Have a more robust notification system. Possibly using XMPP (possibly http://www.zeromq.org/intro:read-the-manual) or Telepathy. Experimentation with 0mq and tcp is going on here: https://github.com/alexhudson/SparkleShare-Server-RnD


## Common UI
* **DONE** Aggregate all logs into one window with the ability to filter. Different colours for every folder event.
* Load new entries whilst scrolling through the log.
* Integrated messaging system like http://frenzyapp.com/
* Emblems on files in the file manager to indicate sync status.

## Mac UI
* **DONE** Use Growl notifications 
* Translations
* Add SparkleShare to the Services menu to check out history of files and copy URLs
* Find a way to add SparkleShare to the Finder bookmarks. Code is there, but blocks on NSMutableArray/Dictionary support in MonoMac.
* Have little numbered badges indicating changes in the status item menu

## Linux UI
* Integrate into GNOME Shell and **DONE** Unity