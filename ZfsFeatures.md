| command  |  Details | Implementation |
| -------- | --------------- |--------|
| version | - | Full | 
| create | filesystem - missing some options | Partial | 
| create |  volume - missing some options | Partial |
| destroy | filesystem |volume - missing a few options | Partial | 
| destroy |  snapshot | Partial |
| clone | snapshot | Full |
| promote| - |Full | 
| list | some options missing | Partial | 
| set | Only filesystem | Partial | 
| get | Only filesystem | Partial | 
| inherit | Only filesystem | Partial | 

**The following is not supported yet but planned**
~~~
mount
unmount
allow
unallow
hold
holds
release
~~~

**Potential future development**
~~~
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