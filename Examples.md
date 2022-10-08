
**Set a filesystem property**
~~~csharp
var zfs = new Core.Zfs();
zfs.Properties.SetProperty("tank/myds","atime","off");
~~~

**Get a filesystem property**
~~~csharp
var zfs = new Core.Zfs();
var propertyValue = zfs.Properties.GetProperty("tank/myds","atime");
Console.WriteLine(propertyValue.Value);
~~~

More examples to come.

Many more examples in the [test project](https://github.com/bjornbouetsmith/ROOT.Zfs/tree/main/Source/ROOT.Zfs.Tests).