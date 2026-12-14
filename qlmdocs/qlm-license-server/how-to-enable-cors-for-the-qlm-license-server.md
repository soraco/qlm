# How to enable CORS for the QLM License Server

### QLM v20+

To enable CORS for the QLM License Server, edit the QlmLicenseServerNetCore\appsettings.json file and add the AllowedOrigins, AllowedHeaders, and AllowedMethods settings as per the example below (adapt as per your requirements).

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  
  "AllowedHosts": "*",
  "AllowedOrigins": "*",
  "AllowedHeaders": "accept;content-type;authorization",
  "AllowedMethods": "POST;GET;OPTIONS",
  "ConnectionStrings": {
    "DefaultConnection": "Provider=MSOLEDBSQL;Data Source=.;Initial Catalog=qlm_db;User Id=qlm_user;Password=xxx;TrustServerCertificate=true",
	"UpgradeConnection": "Provider=MSOLEDBSQL;Data Source=.;Initial Catalog=qlm_db;User Id=qlm_user_upgrade;Password=xxx;TrustServerCertificate=true"
  },
  "AppSettings": {
    "PathBase": "/Qlm/QlmLicenseServerNetCore",
    "CommunicationEncryptionKey": "xxx",
    "AdminEncryptionKey": "xxx",
    "DataEncryptionKey": "",
    "sqlSyntax": "sql",
    "dbEngine": "sqlclient",
    "ProviderName": "System.Data.OleDb",	
    "SqlDateFormat": "dd/MM/yyyy HH:mm:ss",
    "SqlDateTimeFormat": "yyyy-MM-dd HH:mm:ss",
	"Documentation": "true"
  }
}
```

### QLM v19

To enable CORS for the QLM License Server, edit the web.config file of the License Server and add the following fragments in the system.webServer section:

```json
<httpProtocol>
   <customHeaders>
      <add name="Access-Control-Allow-Headers" value="accept, content-type" />
      <add name="Access-Control-Allow-Origin" value="*" />
      <add name="Access-Control-Allow-Methods" value="POST, GET, OPTIONS" />
   </customHeaders>
</httpProtocol>
```

Example:

![mceclip0.png](https://support.soraco.co/hc/article_attachments/360078545012/mceclip0.png)
