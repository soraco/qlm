# How to install the QLM License Server v20

## Overview <a href="#h_01hfsaqpkvh4bjettw218g7seh" id="h_01hfsaqpkvh4bjettw218g7seh"></a>

The License Server is a web service with a SQL Server database that enables the following functionality:

* Online activation
* Server-side license validation
* License Management
* Customer Management
* Analytics
* and much more

<img src="https://soraco.co/wp-content/uploads/2015/06/QLM-Components-e1494513789301.jpg" alt="Quick License Manager Components" height="506" width="720">

&#x20;

The QLM License Server must be installed in the cloud so that it is accessible to your customers.

The system requirements for the QLM License Server are:

* Windows 2012 R2 server or higher.
* [.NET 10 Hosting Bundle ](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)10.0.14 or greater - **make sure you select "Hosting Bundle".**
* Microsoft SQL Server Database (any edition including the free SQL Server Express)
* [Microsoft OLE DB Driver for SQL Server v19](https://learn.microsoft.com/en-us/sql/connect/oledb/download-oledb-driver-for-sql-server?view=sql-server-ver17)
* [Visual C++ Redistributables for x86 and x64 (for Visual Studio 2017)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)
* [WebSocket Protocol ](how-to-install-the-qlm-license-server.md#websocket)must be enabled (required for the QLM Portal)

_Before installing the QLM License Server, make sure the above components are installed on your system. To install IIS and enable ASP.NET on your Windows Server, read this_ [_article_](https://technet.microsoft.com/en-us/library/hh831475\(v=ws.11\).aspx)_._

The License Server can be installed in 2 ways: (a) by running the provided setup program QlmLicenseServerSetup.exe or (b) by executing the installation steps manually.

If you are hosting your own website,  then the procedure **\[1]** below is recommended. If your site is hosted at an ISP, then you may need to use the procedure **\[2]**.

## Automated installation <a href="#h_01hfsapyns07hcs8z4xp1b84cs" id="h_01hfsapyns07hcs8z4xp1b84cs"></a>

### License Server Installation <a href="#h_01hfsavyrrkx81vw6pm4scfmb2" id="h_01hfsavyrrkx81vw6pm4scfmb2"></a>

To install the QLM License Server:

* Locate the setup program in the QLM installation folder. Typically this file is located under:
  * QLM v20 and higher: %Public%\Documents\Quick License Manager\DeployToServer\QlmLicenseServerSetupNetCore.exe
  * QLM v8 and higher: %Public%\Documents\Quick License Manager\DeployToServer\QlmLicenseServerSetup.exe
  * QLM v7: C:\Program Files\Soraco\QuickLicenseMgr\DeployToServer\QlmLicenseServerSetup.exe
* Copy the setup file to your server
* Execute the setup on the server
* Follow the onscreen instructions.

### QLM Management Console Configuration <a href="#h_01hfsapynsp1s2fxt4hz9fph48" id="h_01hfsapynsp1s2fxt4hz9fph48"></a>

To configure the QLM Management Console to connect to your QLM License Server:

* Launch the QLM Management Console&#x20;
* Go to the Manage Keys tab
* Click Sites
* Click Add to add a new site
* Specify a site name
* In the Primary site field, enter the URL to the License Server: For example: [https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi](https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi)
* Set the Database Engine to SQL Server
* Go to the Encryption Keys tab, then click New for CommunicationEncryptionKey and AdminEncryptionKey
* On the server where you installed the QLM License Server, edit each appsettings.json file and update the value of the CommunicationEncryptionKey and AdminEncryptionKey to the values created above (do not remove the curly braces).
* Go back to the QLM Management Console / Manage Keys / Sites  / General tab and click the Test button
* If you get an error saying that no products were found, click the **Upload products to License Server** button.
* Then click on Test again to confirm that all tests pass.

## Manual installation <a href="#h_01hfsapynsq9vt6yv22srqq2mp" id="h_01hfsapynsq9vt6yv22srqq2mp"></a>

### Configuring the Database <a href="#h_01hfsapynshtqsn5teenx8e6sh" id="h_01hfsapynshtqsn5teenx8e6sh"></a>

QLM Professional and Enterprise store license keys as well as customer-related information in a database on the License Server.

* Use the tools provided by your ISP to create a database called qlm\_db. Alternatively, you can execute the sql.createdb.sql script located in:
  * &#x20;%Public%\Documents\Quick License Manager\DeployToServer\QlmLicenseServerNetCore\Db.
  * You may need to modify the path of the database in the script above.
* Execute the script sql.createusers.sql. You may want to modify the password. If you modify the password, update the password in the connectionStrings section of the web.config file.
* Execute the script sql.createtables.sql to create all the QLM tables
* Execute the script sql.aspnetnetcore.sql

### Configuring the web service <a href="#h_01hfsapynsjkqgx1k3txt8qdq8" id="h_01hfsapynsjkqgx1k3txt8qdq8"></a>

* At your ISP, create a new virtual directory called QlmLicenseServerNetCore&#x20;
* Create an Application Pool and associate the virtual directory above to the Application Pool.
* Ensure the Application Pool is configured for No Managed Code

### Configuring the QLM Management Console <a href="#id-01hfsaw2cbata0g1dzabe99w2d" id="id-01hfsaw2cbata0g1dzabe99w2d"></a>

* Launch the QLM Management Console&#x20;
* Go to the Manage Keys tab
* Click Sites
* Click Add to add a new site
* Specify a site name
* In the Primary site field, enter the URL to the License Server: For example: [https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi](https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi)
* Set the Database Engine to SQL Server
* Go to the Encryption Keys tab, then click New for CommunicationEncryptionKey and AdminEncryptionKey
* If you want to configure the QLM Customer Portal to support 3rd party authentication, go to the Authentication tab and set the Client ID of each provider as described in the Authentication Configuration section of this [article](https://support.soraco.co/hc/en-us/articles/360049459532).
* Go to the Deployment tab (formerly Database Connection tab) and enter all the fields on this tab as follows:
  * DB Server Hostname or IP: Your SQL server name (including the instance name). Example: SQLEXPRESS\MYDBSERVER
  * Database Name: qlm or any other name you have entered earlier in the process when you created the database
  * User Name: name of the SQL admin user you specified earlier in the process\
    User Password: password of the SQL admin user you specified earlier in the process
  * Set the URL to the QLM Customer Portal API
  * Set the URL to the QLM Customer Portal App
* Click **Update config files**
* Click Ok
* Upload all the files in the DeployToServer\QlmLicenseServerNetCore folder and subfolders to the virtual directory created above (preserve the directory structure).
* Go back to the QLM Management Console / Manage Keys / Sites  / General tab and click the Test button
* If you get an error saying that no products were found, click the **Upload products to License Server** button.
* Then click on Test again to confirm that all tests pass.

### Important QLM License Server settings <a href="#h_01hfsapynsfq7crhtgv14knwkb" id="h_01hfsapynsfq7crhtgv14knwkb"></a>

The following settings located in the License Server's appsettings.json file are critical.

* Database connection string (refer to the Configure the Database section in the Help)
* Default QLM Engine Version (defaultQlmVersion).
* SQL Syntax(sqlsyntax).
* Communication Encryption Key (communicationEncryptionKey). The communication encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* Admin Encryption Key (adminEncryptionKey). The admin encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.

#### Security Note: <a href="#h_01hfsapyns01p8pzb068738m4s" id="h_01hfsapyns01p8pzb068738m4s"></a>

You need to give the anonymous user (IUSR\_XXX, IWAM\_XXX) "execute" privileges to the bin folder.

#### Recommendations <a href="#h_01hfsapynsvwbnnvhw1dqne7yf" id="h_01hfsapynsvwbnnvhw1dqne7yf"></a>

Change the default Communication and Admin Encryption Keys. If you do not, any other QLM customer may be able to view your data.

### Configuring the QlmCustomerSite <a href="#h_01hfsapynsyqj4se173avq2pwr" id="h_01hfsapynsyqj4se173avq2pwr"></a>

The QlmCustomerSite must be configured as an IIS Application. It cannot share the same Application Pool as the QLM License Server so you need to create a new application pool such as QlmCustomerSiteNetCore. You should deploy the QlmCustomerSiteNetCore folder alongside the QlmLicenseServerNetCore folder. You should never create the QlmCustomerSiteNetCore folder as a subfolder of the QlmLicenseServerNetCore folder.

### Important QlmCustomerSiteNetCore settings <a href="#h_01hfsapynt2x75prpzkng255ry" id="h_01hfsapynt2x75prpzkng255ry"></a>

* Database connection string (refer to the Configure the Database section in the Help)
* Default QLM Engine Version (defaultQlmVersion).
* SQL Syntax(sqlsyntax). Select "sql" (without the double quotes).
* Communication Encryption Key (communicationEncryptionKey). The communication encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* Admin Encryption Key (adminEncryptionKey). The admin encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* webServiceUrl: this is the URL to your QLM License Server. Example: [https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi](https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi)

### Configure the QlmPortal <a href="#h_01hfsapyntrdqytcn7cptnbftf" id="h_01hfsapyntrdqytcn7cptnbftf"></a>

The QlmPortal must be configured as an IIS Application. It cannot share the same Application Pool as the QLM License Server. You should deploy the QlmPortalNetCore folder alongside the QlmLicenseServerNetCore folder. You should never create the QlmPortalNetCore folder as a subfolder of the QlmLicenseServerNetCore folder.

### Important QlmPortal settings <a href="#h_01hfsapyntgkmxa65exss33sa0" id="h_01hfsapyntgkmxa65exss33sa0"></a>

* Database connection string (refer to the Configure the Database section in the Help)
* Default QLM Engine Version (defaultQlmVersion).
* SQL Syntax(sqlsyntax). Select "sql"  (without the double quotes).
* Communication Encryption Key (communicationEncryptionKey). The communication encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* Admin Encryption Key (adminEncryptionKey). The admin encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* webServiceUrl: this is the URL to your QLM License Server. Example: [https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi](https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi)

### Configure the QlmCustomerPortal <a href="#h_01hfsapynvhktepa4vxyrzkbne" id="h_01hfsapynvhktepa4vxyrzkbne"></a>

The QlmCustomerPortal consists of 2 services that must be configured as an IIS Application:

* qlm-portal-api
* qlm-portal-app

Both services cannot share the same Application Pool as the QLM License Server. You should deploy the QlmCustomerPortalNetCore folder alongside the QlmLicenseServerNetCore folder. You should never create the QlmCustomerPortalNetCore folder as a subfolder of the QlmLicenseServerNetCore folder.

#### QlmCustomerPortalNetCore/qlm-portal-api Configuration <a href="#h_01hfsapynv9yty5wcy2t4v33d3" id="h_01hfsapynv9yty5wcy2t4v33d3"></a>

Customize the following settings in the appsettings.json file located in the QlmCustomerPortal/qlm-portal-api folder based on your needs:

* Database connection string (refer to the Configure the Database section in the Help)
* Default QLM Engine Version (defaultQlmVersion).
* SQL Syntax(sqlsyntax). Select "sql" (without the double quotes).
* Communication Encryption Key (communicationEncryptionKey). The communication encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* Admin Encryption Key (adminEncryptionKey). The admin encryption key is used to encrypt data transferred between QLM and the QLM Web service. This key is like a password that protects your data. You should use a value that is hard to guess and at least 8 characters long.
* webServiceUrl: this is the URL to your QLM License Server. Example: [https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi](https://mycompany.net/qlm/QlmLicenseServerNetCore/api/v1/QlmApi)
* AllowedOrigins should be set to your primary domain. For example, if the URL to the qlm-portal-app is: [https://mycompany.net/Qlm/QlmCustomerPortalNetCore/qlm-portal-app  <br>](https://mycompany.net/Qlm/QlmCustomerPortalNetCore/qlm-portal-app)set AllowedOrigins to [https://mycompany.net](https://mycompany.net/company/qlm-portal-app)

#### QlmCustomerPortal/qlm-portal-app Configuration <a href="#h_01hfsapynv8z7rjnqcemd2hgvf" id="h_01hfsapynv8z7rjnqcemd2hgvf"></a>

To configure 3rd party authentication, you need to acquire Client IDs as described [here](https://support.soraco.co/hc/en-us/articles/360049459532).

With a text editor, open the QlmCustomerPortal/qlm-portal-app/assets/appsettings.json file:

* Set the googleLoginKey field to your Google ClientID&#x20;
* Set the facebookLoginKey field to your Facebook App ID.
* Set the azureAuth / clientId field to the Azzure App ClientID
* Set the apiEndpoint to the URL of the QLM Customer Portal API site and append /api to the URL. Example: [https://mycompany.net/Qlm/QlmCustomerPortalNetCore/qlm-portal-api/api](https://mycompany.net/Qlm/QlmCustomerPortalNetCore/qlm-portal-api/api)

With a text editor, open the QlmCustomerPortal/qlm-portal-app/index.html file:

* Locate the \<base href=""> entry
* Set the value of href to the path of your qlm-portal-app virtual directory. For example, if the URL to the qlm-portal-app is: [https://mycompany.net/Qlm/QlmCustomerPortalNetCore/qlm-portal-app  <br>](https://mycompany.net/Qlm/QlmCustomerPortalNetCore/qlm-portal-app)[,](https://qlm3.net/company/qlm-portal-app,) set href to "/company/qlm-portal-app/"

### How to enable the WebSocket Protocol <a href="#websocket" id="websocket"></a>

The WebSocket protocol must be enable when using the QLM Portal.

To enable it on Windows Server:

* Launch the Server Manager
* Click Manage / Add Roles and Features
* Select "Role-based or feature-based installation"
* Select your server
* Expand Web Server IIS
* Expand Web Server
* Expand Application Development
* Check "WebSocket Protocol"
* Click Next and complete the wizard

<figure><img src="../.gitbook/assets/image (112).png" alt=""><figcaption></figcaption></figure>

To enable it on Windows 11:

* Launch the Control Panel
* Click Programs
* Click "Turns Windows features on or off"
* Expand Internet Information Services
* Expand "World Wide Web Services
* Expand Application Development Features
* Check "WebSocket Protocol"
* Click OK

<figure><img src="../.gitbook/assets/image (114).png" alt=""><figcaption></figcaption></figure>





