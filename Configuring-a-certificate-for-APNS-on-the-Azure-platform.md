This solution **doesn't require storing a separate certificate file** and it requires **only a single certificate to be uploaded** to Azure.

So, follow these steps to configure APNS on Azure.

1. Create your APNS certificate and export it with private key to p12 file. This process is described [here](https://github.com/Redth/PushSharp/wiki/How-to-Configure-&-Send-Apple-Push-Notifications-using-PushSharp).
1. Rename p12 file to pfx. It has the same format, only the extension changes.
1. Upload it to Azure portal (Cloud Service -> Certificates -> Upload). After the upload remember the certificate's thumbprint. It's right in the cloud service certificates list.
1. In your application you can get the certificate with the following code:
```c#
var thumbprint = @"YOUR_CERTIFICATE_THUMBPRINT_IS_HERE";
var store = new X509Store(StoreName.My, StoreLocation.LocalMachine);
store.Open(OpenFlags.OpenExistingOnly | OpenFlags.ReadOnly);

var certificate = store.Certificates
  .Cast<X509Certificate2>()
  .SingleOrDefault(c => string.Equals(c.Thumbprint, thumbprint, StringComparison.OrdinalIgnoreCase));

var channel = new ApplePushChannelSettings(true, certificate);
...
```
1. Declare the certificate in ServiceDefinition.csdef:
```xml
<WorkerRole name="WorkerApp" vmsize="ExtraSmall">
    <Certificates>
      <Certificate name="ApplePushCertificate" storeLocation="LocalMachine" storeName="My" permissionLevel="limitedOrElevated" />
    </Certificates>
    ...
</WorkerRole>
```
Elevated mode is needed to give access to the certificate's private key for this role.

The end.



#When Using an Azure Web App

Push notification certificates are uploaded to a web app via the azure portal. (Settings > Custom Domains and SSL > Certificates) 

Change the ".p12" file extension to ".pfx"

**This part is crucial:** 
Add this Application Setting to your Azure Web App (Application Settings > App Settings) 

Key: WEBSITE_LOAD_CERTIFICATES 

Value: * (meaning it will load all certificates in the Certificate Store for this Web App)


Note: you'll probably want to set the Web App to be always running so your APNS connections aren't being closed and reopened all the time. Requires Basic pricing tier or above.