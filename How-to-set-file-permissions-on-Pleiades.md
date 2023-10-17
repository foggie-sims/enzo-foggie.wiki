Syntax for setting permissions on Pleiades. This uses "file access control lists" which is different from the usual unix chmod syntax. 

> setfacl -R -m g:s1938:rx _directory_to_set_

s2358 should be the project group ID, s2358 is current for FOGGIE as of Oct 2023. 

