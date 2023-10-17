Syntax for setting permissions on Pleiades. This uses "file access control lists" which is different from the usual unix chmod syntax. 

> setfacl -R -m g:s1938:rx _directory_to_set_

s2358 should be the project group ID, s2358 is current for FOGGIE as of Oct 2023. 

The -R makes it recursive on directories under _directory_to_set_ in the filesystem. This can take a while for very large filesystem trees but you can run it in the background if that helps. 
