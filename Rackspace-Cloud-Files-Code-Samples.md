# CloudFilesProvider Samples

Here we will provide samples for basic operation on `CloudFilesProvider`.

[![ScreenShot](http://464727617b0a4fbbb1d0-bf74c6f0bc9ac6e453304f392eca08d9.r73.cf1.rackcdn.com/cloud_files.png)](http://openstacknetsdk.org/files.html)

`CloudServersProvider` requries we pass in `CloudIdentity`. We can create `CloudIdentity` by passing any 2 combination _Username/Password_ or _Username/APIKey_.

```c#
var cloudIdentity = new CloudIdentity() { Username = "username", Password = "password" };
```
or
```c#
var cloudIdentity = new CloudIdentity() { APIKey = "apikey", Username = "username" };
```

[For more information on IdentityProvider](https://github.com/rackspace/openstack.net/wiki/Rackspace-Identity-Code-Samples)

There are 2 ways to pass in the identity credentials to `CloudFilesProvider`: 

1. In the constructor.

2. Into each method individually.

Our samples below will assume the identity has been passed into the constructor.

## Container
### Create Container

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
ObjectStore createContainerResponse = cloudFilesProvider.CreateContainer("Container Name");
```

**Note**: If you don't pass in region, default region is assumed. Here is an example with region.

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
ObjectStore createContainerResponse = cloudFilesProvider.CreateContainer("Container Name",region:"DFW");
```

Check the `createContainerResponse` for status `ObjectStore.ContainerCreated` for container creation.

Here are the `ObjectStore` values.

> `Unknown`

> `ContainerCreated`

> `ContainerExists`

> `ContainerDeleted`

> `ContainerNotEmpty`

> `ContainerNotFound`

> `ObjectDeleted`

> `ObjectCreated`

> `ObjectPurged`

### Delete Container

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
ObjectStore containerDeleteResponse = cloudFilesProvider.DeleteContainer("Container Name");
```

Check the `containerDeleteResponse` for status `ObjectStore.ContainerDeleted` for container deletion. 

### List Container in default region

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
IEnumerable<Container> containerList = cloudFilesProvider .ListContainers();
```

### List Container in specific region

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
IEnumerable<Container> containerList = cloudFilesProvider.ListContainers(region:"ord");
```

### List Objects in Container

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
IEnumerable<ContainerObject> containerObjectList = cloudFilesProvider.ListObjects("container name");
```

### Make Container Public (CDN Enable)

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.EnableCDNOnContainer("container name");
```

### Make Container Private (CDN Disable)

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.DisableCDNOnContainer("container name"); 
```
### Enable Static on Container

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.EnableStaticWebOnContainer("container name", "web index", "web error", "web listings css", "web listing");

```

### Disable Static on Container

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.DisableStaticWebOnContainer("container name");
```

## Files (Objects)

### Creating Objects from Stream

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
var fileName = "file_name.jpg";
using(var stream = System.IO.File.OpenRead("c:\filepath\file_name.jpg")){
    cloudFilesProvider.CreateObject("container name", stream, "object_save_name.jpg");
}
```

### Creating Objects from File

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.CreateObjectFromFile("container name", @"c:\directory\test.jpg", "test.jpg");
```

### Save Object to File

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.GetObjectSaveToFile("container name", @"c:\\save Directory\\", "test.jpg");
```

### Delete Object

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
ObjectStore deleteObjectResponse = cloudFilesProvider.DeleteObject("container name", "test.jpg");
```

### Copy Object from one container to another

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
ObjectStore copyObjectResponse = cloudFilesProvider.CopyObject("source container name", "source object name", "destination container name", "destination object name");
```

### Copy Object from one container to another using Internal URL

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
ObjectStore copyObjectResponse = cloudFilesProvider.CopyObject("source container name", "source object name", "destination container name", "destination object name", useInternalUrl:true);
```

### Purge Public Object from container

```c#
var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);
cloudFilesProvider.PurgeObjectFromCDN("container name", "object name");
```

##Troubleshooting
### Error:The user does not have access to the requested service or region.

There is a possibility that default region is not set for your account. Try passing in the optional region parameter.
For example:
`cloudFileProvider.ListContainers(region: “DFW”);`    