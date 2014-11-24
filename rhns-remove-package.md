~~~
Usage: rhns-remove-package.py [options]

This script will backup a list of packages before removing them from the
database.  REMEMBER TO BACKUP YOUR DATABASE BEFORE USING IT

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit

  Connection options:
    Those options are required when running the restore part

    -H SATHOST, --host=SATHOST
                        hostname of the satellite to use - use if localhost
                        does not work
    -L SATUSER, --login=SATUSER
                        User to connect to the satellite API
    -P SATPWD, --password=SATPWD
                        Password to connect to the satellite API

  General options:
    Can be used in all calls, are not required

    -v, --verbose       Enables debug output
    -f BACKUPFILE, --file=BACKUPFILE
                        File to use to save / load the data. Will be
                        overwritten if exists previously!
    -p PID, --pid=PID   ID of the package for which channel associations need
                        to be backed up or need to be deleted

  Actions:
    Use only one of those

    --list              Loads the backup file and  lists its contents
    --backup            Runs the backup and nothing else
    --remove            Removes the rpms after taking a backup - requires
                        confirmation at runtime
    --restore           Attempts to add back the rpms from the backup - the
                        packages must have been re-added correctly to the
                        satellite before use.
    --restore-alt       Attempts to add back the rpms from the backup - the
                        packages must have been re-added correctly to the
                        satellite before use.  Uses an alternative method for
                        the search
~~~

functions like rhns-remove-unknown-provider (based on the same code) but affects only one package.