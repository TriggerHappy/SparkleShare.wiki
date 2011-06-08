### Backend
* Allow plugins for various Git based hosting services
* **DONE** Allow different backends
* Support a new backend that focuses more on space efficiency instead of history (SFTP/Unison/rsync/git-annex to be decided)
* Have a more robust notification system. Possibly using XMPP (possibly http://www.zeromq.org/intro:read-the-manual) or Telepathy. Experimentation with 0mq and tcp is going on here: https://github.com/alexhudson/SparkleShare-Server-RnD


## Common UI
* Aggregate all logs into one window with the ability to filter. Different colours for every folder event.
* Load new entries whilst scrolling through the log.
* Integrated messaging system like http://frenzyapp.com/
* Emblems on files in the file manager to indicate sync status.

## Mac UI
* Translations
* Add SparkleShare to the Services menu to check out history of files and copy URLs
* **DONE** Use Growl notifications 
* Find a way to add SparkleShare to the Finder bookmarks
* Have little numbered badges indicating changes in the status item menu

## Linux UI
* Try to integrate into GNOME Shell