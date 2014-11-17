This tool backs up a list of affected packages, removes the unknown providers from Red Hat channels, then can be used to restore the relations after the packages are re-added.

~~~
usage: rhns-remove-unknown-provider.py [options]

This script will backup a list of packages before removing them from the
database.  REMEMBER TO BACKUP YOUR DATABASE BEFORE USING IT

options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit

  Connection options:
    Those options are required when running the restore part

    -H SATHOST, --host=SATHOST
                        hostname of the satellite to use - use if localhost
                        does not work
    -l SATUSER, --login=SATUSER
                        User to connect to the satellite API
    -p SATPWD, --password=SATPWD
                        Password to connect to the satellite API

  General options:
    Can be used in all calls, are not required

    -v, --verbose       Enables debug output
    -f BACKUPFILE, --file=BACKUPFILE
                        File to use to save / load the data. Will be
                        overwritten if exists previously!

  Actions:
    Use only one of those

    --list              Loads the backup file and  lists its contents
    --backup            Runs the backup and nothing else
    --remove            Removes the rpms after taking a backup - requires
                        confirmation at runtime
    --restore           Attempts to add back the rpms from the backup - the
                        packages must have been re-added correctly to the
                        satellite before use.
~~~

this page is a filler that will be edited later.

script [here](https://github.com/FDewaleyne/rhns-utils/blob/master/db-tools/rhns-remove-unknown-provider.py)