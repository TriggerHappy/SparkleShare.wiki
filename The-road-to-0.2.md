### Documentation
* Write some documentation on how to set up your own server.

### Backend
* DONE Only use a new ssh-agent when there are no keys added to the current one
* DONE Set up a free anonymous centralised notification server as a fallback for those without a notification system on their own server
* DONE Fix memory issues with the event log and big repositories
* DONE Make sure polling/notifications work properly (specially after a reconnect)
* DONE Revisit the change detection algorithm
* DONE Follow exclude rules

### Common UI
* DONE About dialog
    * DONE Mac
    * DONE Linux

### Mac UI
* DONE Refresh the status item icons
* DONE Warn about Git not being installed and inform were to get it

### Linux UI
* DONE Revisit "Show Notifications" menu item
* DONE Clean up the HTML for the event log
* DONE Merge the webkit branch
* DONE Make sure the webview based event log still looks native
* DONE Make sure to re-enable libnotify bubbles
* DONE Make sure that the Linux UI has the same controller events hooked up as the Mac UI