# Upgrade Details

### Upgrade from QLM v1x to QLM v21

#### Upgrade your code

Search your code for a reference to the QLM License Server URL (ends with qlmservice.asmx). If you find a hard coded reference to the QLM License Server URL, update it to the new URL which will typically look like:&#x20;

{% embed url="https://yourserver/Qlm/QlmLicenseServerNetCore/api/v1/QlmApi" %}

#### Upgrade the XML Settings file

The XML settings file is typically used by your application to initialize your product definition and as input to the QLM License Wizard. It contains a reference to the QLM License Server URL. This file will need to be regenerated after you upgrade your QLM Management Console to v21.

To regenerate the XML settings file:

* Upgrade the QLM Management Console to v21
* Launch the QLM Management Console
* Go to the Protect Your Application wizard
* Step to the "Customize the Look & Feel..." page
* Set the QlmCustomerSiteUrl (QLM Self Help) and QlmLicenseServerUrl (Primary License Server) properties to your own URLs
* Then click Next, save the files and deploy the new XML file with your application

Important: Do not forget to update your application to reference the QLM v21 binaries (QlmLicenseLib.dll, QlmLicenseWizard.exe)

<figure><img src="../../.gitbook/assets/image (131).png" alt=""><figcaption></figcaption></figure>
