
## Filesystem property examples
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

## Zpool examples 
Create a mirror pool, with a spare disk
~~~csharp
var disks = zfs.ListDisks();

var disksToUse = disks.Where(d => d.DeviceName == "/dev/sda" || d.DeviceName == "/dev/sdb");
var spare = disks.First(d => d.DeviceName == "/dev/sdc");
var args = new PoolCreationArgs
{
    Name = "data",
    MountPoint = "/mnt/data",
    VDevs = new VDevCreationArgs[]
    {
        new()
        {
            Type = VDevCreationType.Mirror,
            // prefer id, since its stable (comes from /dev/disk/by-id/
            Devices = disksToUse.Select(d=>d.Id).ToArray() 
        },
        new()
        {
            Type = VDevCreationType.Spare,
            Devices = new[]{ spare.Id}
        }
    }
};
var status = zfs.Pool.CreatePool(args);
if (status.State != State.Online)
{
    Console.WriteLine(status.StatusText);
}
~~~

More examples to come.

Many more examples in the [test project](https://github.com/bjornbouetsmith/ROOT.Zfs/tree/main/Source/ROOT.Zfs.Tests).