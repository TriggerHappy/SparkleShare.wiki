This page is a draft of what the standard SparkleShare Web API would look like. The API can
be used to make web and mobile interfaces to browse the remote folder.

REST API

The user needs to authenticate first and will receive a token.
What should be possible:

### Users
* get user info
* add a user
* remove a user

```shell
GET https://127.0.0.1/api/user/info/3141/e855e4f6ca2c86dc6def06ab047c0e90
<?xml version="1.0"?>
<user>
  <id>3141</id>
  <name>Hylke Bons</name>
  <email>hylkebons@gmail.com</email>
</user>
```

### Remote Folders
* get a list of remote folders
* add a remote folder
* add a user to a remote folder
* remove a user from a remote folder
* remove a remote folder
* get remote folder info
* get a list of users on a remote folder

```shell
GET https://127.0.0.1/api/folder/list/e855e4f6ca2c86dc6def06ab047c0e90
<?xml version="1.0"?>
<folder-list>
  <folder>
    <name>Web designs</name>
    <size>2938643</size>
  </folder>
  <folder>
    <name>Icons</name>
    <size>194534</size>
  </folder>
</folder-list>
```

### Files
* get file list
* download a file
* upload a file
* get file info