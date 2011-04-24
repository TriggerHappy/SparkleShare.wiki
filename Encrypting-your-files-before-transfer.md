If you feel like using your own private server for your work isn't quite secure enough, you can apply this little hack using GPG to encrypt your files with a password before they're send over the the server. If this feature will prove itself useful enough it will be integrated into SparkleShare.

Please be aware that this method is very innefficient, as you will lose the benefits of git's effective packing of files, but it does provide you more privacy on the server side. Also, this method does not encrypt filenames. If you forget your password, there's no way to get the contents of your files back, so be careful.
Create a new git repository

This trick will only work on empty repositories, as encrypting/decrypting happens on local files being added/removed in the staging area. Add your repository to SparkleShare using the "Add Remote Folder..." dialog.

Now go to your newly added folder (assuming the folder is called 'secrets') and set up a password:

```shell
cd ~/SparkleShare/secrets
echo your_password > .git/password
```

Set up a filter for git to pass files through by adding the following lines to ~/SparkleShare/secrets/.git/config:
```shell
[filter "crypto"]
	smudge = gpg -q --batch --no-tty --passphrase `cat .git/password` --no-mdc-warning
	clean  = gpg -q --batch --no-tty --passphrase `cat .git/password` -c
```

Tell git to run all files through the filter:
```shell
echo "* filter=crypto" >> .gitattributes
```

