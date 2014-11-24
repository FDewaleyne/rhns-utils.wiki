_This tool backs up a list of affected packages, removes the unknown providers from Red Hat channels, then can be used to restore the relations after the packages are re-added._

The script can be found [here](https://github.com/FDewaleyne/rhns-utils/blob/master/db-tools/rhns-remove-unknown-provider.py)

## Usage output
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
    --cleanup           Clears packages that don't have a channel from the
                        backup file

~~~

## How to use the script
1. Do a full backup of your database
2. Use the script to backup the list of packages affected (or remove, you will have the option to make a backup. This backup is *not* a full database backup and only indicates what packages to try to associate back again in custom channels)

  ~~~
  # python rhns-remove-unknown-provider.py --remove -f rhns-backup
  ~~~
3. sync the whole satellite again on a clean cache

  ~~~
  # rm -rvf /var/cache/rhn/satsync/*
  # satellite-sync --debug-level=5 
  ~~~
4. refresh the rhn-search index (you may need to also update your satellite if you don't use the latest schema - the first few schema released for satellite 5.6 are known to have issues with this!)

  ~~~
  # service rhn-search cleanindex
  ~~~
  _wait 15 minutes to an hour to regenerate the index - this will ensure that we have good matches later_
5. run the restoration

  ~~~
  # python rhns-remove-unknown-provider.py --restore -f rhns-backup | tee rhns-restore.out
  ~~~