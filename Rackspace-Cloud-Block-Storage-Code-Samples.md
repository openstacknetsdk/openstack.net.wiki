#CloudBlockStorageProvider
Here we will provide samples for basic operation on `CloudFilesProvider`.

[![ScreenShot](http://464727617b0a4fbbb1d0-bf74c6f0bc9ac6e453304f392eca08d9.r73.cf1.rackcdn.com/block_storage.png)](http://soa.li/mRfTUWF)

`CloudBlockStorageProvider` requires we pass in `CloudIdentity`. 

We can create `CloudIdentity` by passing any 2 combination. _Username/Password_ or _Username/APIKey_.

``` C#
var cloudIdentity = new CloudIdentity() { Username = "username", Password = "password" };
```
or
```C#
var cloudIdentity = new CloudIdentity() { APIKey = "apikey", Username = "username" };
```

[For more information on IdentityProvider](https://github.com/rackspace/openstack.net/wiki/Rackspace-Identity-Code-Samples)

There are 2 ways to pass in the identity credentials to `CloudBlockStorageProvider`: 

1. In the constructor.

2. Into each method individually.

Our samples below will assume the identity has been passed into the constructor.

##Volumes
### Create Volume
<pre>

              var provider = new CloudBlockStorageProvider();
              bool volumeCreatedResponse = provider.CreateVolume(100, "Test Volume Description", 
                                              "Test Volume", null, "SATA", null, cloudIdentity);

</pre>

### List Volumes
<pre>

              var provider = new CloudBlockStorageProvider();
              IEnumerable&#60Volume&#62 volumeListResponse = provider.ListVolumes(null, cloudIdentity);

</pre>
### Show Volume
<pre>

              var provider = new CloudBlockStorageProvider();
              Volume singleVolumeResponse = provider.ShowVolume({volume_id}, null, cloudIdentity);

</pre>
### Delete Volume
<pre>

              var provider = new CloudBlockStorageProvider();
              bool deleteVolumeResult= provider.DeleteVolume({volume_id}, null, cloudIdentity);

</pre>
### Volume State Helper Methods
#### Wait For Volume To Be Available
<pre>

              var provider = new CloudBlockStorageProvider();
              Volume volumeDetails = provider.WaitForVolumeAvailable({volume_id}, null, cloudIdentity);

</pre>
#### Wait For Volume To Be Deleted
<pre>

              var provider = new CloudBlockStorageProvider();
              bool volumeWaitForDeletedResult = provider.WaitForVolumeDeleted({volume_id}, null, cloudIdentity);


</pre>
#### Wait For Volume Specific State
<pre>

              var provider = new CloudBlockStorageProvider();
              Volume volumeWaitForStateResult = provider.WaitForVolumeState({volume_id}, VolumeState.AVAILABLE,
                                                                   new[] { VolumeState.ERROR, VolumeState.ERROR_DELETING }, 
                                                                   10, 5000, null, cloudIdentity);

</pre>

##Volume Types
### List Volume Types
<pre>

              var provider = new CloudBlockStorageProvider();
              IEnumerable&#60VolumeType&#62 volumeTypeListResponse = provider.ListVolumeTypes(null, cloudIdentity);

</pre>
### Describe Volume Type
<pre>

              var provider = new CloudBlockStorageProvider();
              VolumeType describeVolumeTypeResponse = provider.DescribeVolumeType({volume_type_id}, null, cloudIdentity);

</pre>

##Snapshots
### Create Snapshot
<pre>

              var provider = new CloudBlockStorageProvider();
              bool snapshotCreatedResponse = provider.CreateSnapshot({volume_id}, true, "Test Snapshot Name",
                                                                      "Test Snapshot Description", null,
                                                                      cloudIdentity);

</pre>
### List Snapshots
<pre>

              var provider = new CloudBlockStorageProvider();
              IEnumerable&#60Snapshot&#62 snapshotListResponse = provider.ListSnapshots(null, cloudIdentity);

</pre>
### Show Snapshot
<pre>

              var provider = new CloudBlockStorageProvider();
              Snapshot singleSnapshotResponse = provider.ShowSnapshot({snapshot_id}, null, cloudIdentity);

</pre>
### Delete Snapshot
<pre>

              var provider = new CloudBlockStorageProvider();
              bool deleteSnapshotResult = provider.DeleteSnapshot({snapshot_id}, null, cloudIdentity);

</pre>
### Snapshot State Helper Methods
#### Wait For Snapshot To Be Available
<pre>

              var provider = new CloudBlockStorageProvider();
              Snapshot snapshotDetails = provider.WaitForSnapshotAvailable({snapshot_id}, null, cloudIdentity);

</pre>
#### Wait For Snapshot To Be Deleted
<pre>

              var provider = new CloudBlockStorageProvider();
              bool snapshotWaitForDeletedResult = provider.DeleteSnapshot({snapshot_id}, null, cloudIdentity);


</pre>
#### Wait For Specific Snapshot State
<pre>

              var provider = new CloudBlockStorageProvider();
              Snapshot snapshotWaitForStateResult = provider.WaitForSnapshotState({snapshot_id}, SnapshotState.AVAILABLE,
                                                                   new[] { SnapshotState.ERROR, SnapshotState.ERROR_DELETING }, 
                                                                   10, 5000, null, cloudIdentity);

</pre>