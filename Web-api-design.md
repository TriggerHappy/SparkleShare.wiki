This page is a draft of what the standard SparkleShare Web API would look like. The API can
be used to make web and mobile interfaces to browse the remote folder.

REST API

The user needs to authenticate first and will receive a token.

What should be possible:
* Users
** get a list of remote folders
** get a list of users on a remote folder
** get user info
** add a user
** remove a user

* Remote Folders
** add a remote folder
** add a user to a remote folder
** remove a user from a remote folder
** remove a remote folder
** get remote folder info

* Files
** get file list
** download a file
** upload a file
** get file info