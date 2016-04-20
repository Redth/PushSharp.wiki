# What to do with Push Notification Certificates
Push notification certificates are uploaded to a web app via the azure portal. (Settings > Custom Domains and SSL > Certificates)
Change the ".p12" file extension to ".pfx"

Add this Application Setting to the Azure Web App (Application Settings > App Settings)
Key: WEBSITE_LOAD_CERTIFICATES
Value: * (meaning it will load all certificates in the Certificate Store for this Web App)