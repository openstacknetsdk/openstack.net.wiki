Coming Soon.
```CloudFilesProvider``` requires we pass in ```CloudIdentity```. We can create ```CloudIdentity``` by passing any 2 combination. _Username/Password_ or _Username/APIKey_.

`var cloudIdentity = new CloudIdentity() { Username = "username", Password = "password" };`

or

`var cloudIdentity = new CloudIdentity() { APIKey = "apikey", Username = "username" };`

[For more information on IdentityProvider](https://github.com/rackspace/openstack.net/wiki/Rackspace-Identity-Code-Samples)

## Container
### Create Container

`var cloudFilesProvider = new CloudFilesProvider(cloudIdentity);`
`var createContainerResponse = cloudFilesProvider.CreateContainer("Container Name");`

You can also have an option of passing `CloudIdentity` to individual methods.

`var createContainerResponse = cloudFilesProvider.CreateContainer("Container Name", identity:cloudIdentity);`


## Files (Objects)

## Account