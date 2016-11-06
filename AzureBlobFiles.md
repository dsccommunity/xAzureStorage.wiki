**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Path** | Key | String | The local path on the file system that will contain files from Azure | |
| **StorageAccountName** | Required | String | The name of the storage account in Azure to copy files from | |
| **StorageAccountKey** | Required | String | The storage account key to use when accessing files in Azure | |
| **StorageAccountContainer** | Required | String | The name of the container to download files from in the storage account | |
| **ValidateCheckSum** | Write | Boolean | True if the checksum of the files should be checked as well as whether or not they exist locally, false to skip checksum checking and only download when they don't exist locally | |

# Description

This resource will download the contents of a specific container in Azure blob
storage to the specified local folder. By default it will check that the
contents of the file match (using the hash value locally and stored in Azure)
but it can also ignore the hashes and just look to download files that are
missing from the local file system instead.

**Examples**


***Example 1***

    This example shows how to download the contents of a storage container
    named 'container1' in a storage account called 'myfakeaccount' to
    "C:\sample path"


Configuration Example
{
    Import-DscResource -ModuleName AzureStorageDsc

    node localhost
    {
        AzureBlobFiles ExampleFiles 
        {
            Path                    = "C:\sample path"
            StorageAccountName      = "myfakeaccount"
            StorageAccountContainer = "container1"
            StorageAccountKey       = "Your Storage Key Goes Here"
        }
    }
}
