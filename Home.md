Welcome to the rhns-utils wiki!
Here is a list of the scripts currently documented in here :

- [consumption-report.py](https://github.com/FDewaleyne/rhns-utils/wiki/consumption-report) - script displaying useful information related to entitlement consumption on satellite 5
- [check-varsat.py](https://github.com/FDewaleyne/rhns-utils/wiki/check-varsat) - script checking the validity of rpms located in `/var/satellite` under satellite 5
- [package-consistency-checker](https://github.com/FDewaleyne/rhns-utils/wiki/package-consistency-checker) - a tool that works with satellite 5 to help remove specific inconsistencies in the satellite database. Only use after reading the documentation, `spacewalk-fsck` can be used to detect some of the same issues this script addresses.
- [rhns-remove-unknown-provider](https://github.com/FDewaleyne/rhns-utils/wiki/rhns-remove-unknown-provider) - a tool to remove content from an Unknown provider showing in Red Hat channels. It is able to restore the relations to the correct packages after it has been added back to the satellite.
- [rhns-remove-package](https://github.com/FDewaleyne/rhns-utils/wiki/rhns-remove-package) - a tool to remove one specific package. It is able to repeat the associations of that package after it has been added back to the satellite.
- [regen-repodata.py](https://github.com/FDewaleyne/rhns-utils/wiki/regen-repodata) - this is a debug tool meant to help trigger the regeneration of repodata.
- [rhns-orgreset.py](https://github.com/FDewaleyne/rhns-utils/wiki/rhns-orgreset) - a script to reset the consumption in sub organizations to their actual consumption. useful when hitting certificate activation issues on satellite 5 but only if the consumption is spent in sub organization allocations.