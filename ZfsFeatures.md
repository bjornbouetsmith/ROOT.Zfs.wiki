| command  |  Details | Implementation |
| -------- | --------------- |--------|
| version | - | Full | 
| create |  dry-run not implemented | Full | 
| destroy | filesystem |volume - missing a few options | Partial | 
| destroy |  snapshot | Partial |
| clone | snapshot | Full |
| promote| - |Full | 
| list | - | Full | 
| set | - | Full | 
| get | - | Full | 
| inherit |  | Full | 
| mount | | Full | 
| unmount | | Full | 
| hold | | Full | 
| holds | | Full | 
| release | | Full | 

**Future**
~~~
rename
rollback
~~~

**Potential future development**
~~~
allow
unallow
load-key
unload-key
change-key
userspace
groupspace
share
unshare
send - would require a stream as destination - or something similar
receive - would require a stream as input - or something similar
~~~

**Not supported and will probably not be supported unless I receive a demand for it**
~~~
project [-d|-r] <directory|file ...>
project -c [-0] [-d|-r] [-p id] <directory|file ...>
project -C [-k] [-r] <directory ...>
project [-p id] [-r] [-s] <directory ...>
projectspace
diff [-FHt] <snapshot> [snapshot|filesystem]
redact <snapshot> <bookmark> <redaction_snapshot> ...
wait [-t <activity>] <filesystem>
~~~