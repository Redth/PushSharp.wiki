This is a step by step Picture guide that will show you how to set up your Apple App to be enabled for sending push notifications, create the proper certificates for sending push notifications, and how to configure your PushSharp code to send out push notifications.

I cannot stress enough about how important it is in this process to make sure you are using the right Push SSL Certificates (either Development/Sandbox or Production), as well as the type of provisioning profile you are using to generate your device tokens!  Almost everyone who has issues with sending notifications, has an issue with not setting this up properly!

**Sandbox/Development** <=> **Development Push SSL Certificate** <=> **Development Provisioning Profile App Signing**
**Production** <=> **Production Push SSL Certificate** <=> **AdHoc or AppStore Provisioning Profile App Signing**

## Step 1
Login to the iOS Dev Center, and continue to the iOS Provisioning Portal
![Step 1](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-001.png)

## Step 2
Go to the App IDs section to setup Push Services for your App
![Step 2](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-002.png)

## Step 3
If you already have an App ID, continue to Step 5
![Step 3](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-003.png)

## Step 4
![Step 4](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-004.png)

## Step 5
If Push is already enabled for your App, it may be worth going in to configure it again, and regenerate your certificates, unless you know for certain that the private and public keys for your certificates are already exported in a .p12 file, or you know where they are to obtain a .p12 file with them.  If that didn't make any sense, or push is not already enabled, or it is enabled but no certificates have been created, continue following!
![Step 5](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-005.png)

## Step 6
![Step 6](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-006.png)

## Step 7
NOTE: After this guide, you will repeat steps 7 through 20 for the 'Production' Push SSL Certificate.
![Step 7](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-007.png)

## Step 8
![Step 8](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-008.png)

## Step 9
![Step 9](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-009.png)

## Step 10
![Step 10](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-010.png)

## Step 11
![Step 11](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-011.png)

## Step 12
![Step 12](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-012.png)

## Step 13
![Step 13](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-013.png)

## Step 14
![Step 14](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-014.png)

## Step 15
![Step 15](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-015.png)

## Step 16
![Step 16](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-016.png)

## Step 17
![Step 17](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-017.png)

## Step 18
IMPORTANT: Make sure your Certificate has the private key associated with it in your keychain.  Some people make the mistake of going into the provisioning portal on a different development machine, and simply downloading the Push certificate that's already been created previously.  If you do this on a different machine, it will NOT have the private key, and you will not be able to use it to connect to send notifications.  One way you can tell if the private key exists in Keychain is if there's a little grey triangle beside the certificate that when clicked, expands the certificate to show the private key associated with it.
![Step 18](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-018.png)

## Step 19
![Step 19](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-019.png)

## Step 20
![Step 20](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-020.png)

## Step 21
![Step 21](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-021.png)

## Step 22
![Step 22](https://github.com/Redth/PushSharp/raw/master/Documentation/APNS-Guide-Images/apns-guide-022.png)


That's it!  As mentioned before, you can repeat steps 7 through 20 for your Production certificate.  Good luck!