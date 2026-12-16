# What's new in QLM v21 and upgrade procedure

QLM v21 (build 21.0.26344.2) was released on December 10, 2026.

-> [Latest Version Release Notes](https://soraco.co/products/qlm/ReleaseNotes.html)

Quick License Manager (QLM) v21 introduces new features as well as server security hardening.

{% hint style="info" %}
&#x20;**QLM v21 requires a License Server upgrade.** We strongly recommend that all customers upgrade to this version to benefit from the security fixes. See the Upgrade Procedure below.&#x20;
{% endhint %}

{% hint style="info" %}
If you are migrating from QLM v1x to QLM v21 directly (bypassing v20), please review the [QLM v20 Release notes ](https://docs.soraco.co/docs/announcements/whats-new-in-qlm-v20-and-upgrade-procedure)for v20 regarding URL updates and new server and client requirements.
{% endhint %}

#### Security

* **QLM License Server:** Addressed several security vulnerabilities. Please upgrade to this version to address these security issues.
* **New DB connection configuration:** For security reasons, a new DB connection configuration is recommended. For more information, see [QLM v21+ DB Connection](https://docs.soraco.co/docs/qlm-license-server/qlm-v21+-db-connection).
* **Certificate pinning (new):** When calling any QLM API that connects to the QLM License Server, you can now configure the API to verify that the URL you are connecting to is pinned to a certificate by setting the `QlmLicense.LicenseServerPinnedPublisher` property.

#### Breaking Changes

* **URL Redirector (QLM Pro):** The URL Redirector now requires an https connection and will not work with http connections. Please ensure your server is configured to use https.
* **QLM Customer Site, ResetPassword page:** The ResetPassword page now requires that the server property `server configuration/customerSiteUrl` is set.
* **QLM Customer Site, email templates:** Email templates are now loaded from the database only. Loading email templates from a physical file on the server is no longer supported. This affects:
  * The QLM Trial Registration page and method.
  * The email template used to reset a password.
* **QLM Customer Site, Register API call:** For security reasons, the QlmCustomerSite/Register method now requires authentication by default. Authentication is performed by specifying the `is_vendor`, `is_user`, and `is_pwd` arguments similarly to most HTTP API calls. For more details about QLM's basic authentication, [click here](https://docs.soraco.co/docs/how-to/how-to-define-the-user-password-associated-to-an-ecommerce-provider). You can revert back to the previous non authenticated approach by setting the server property customerSite/`registrationMethodRequiresAuthentication` to `false`.

### New Requirements

* The QLM Management Console now requires .NET 10 (requires Windows 10 or higher).
* The QLM Management Console and the QLM Portal now reference DevExpress 26.1.6.
* New License Server requirements:
  * You must install the [.NET 10 Hosting Bundle ](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)10.0.14 or greater. **Please make sure to download the "Hosting Bundle".**
  * You must install [Microsoft OLE DB Driver for SQL Server v19](https://learn.microsoft.com/en-us/sql/connect/oledb/download-oledb-driver-for-sql-server?view=sql-server-ver17)
  * You must install [Visual C++ Redistributables for x86 and x64 (for Visual Studio 2017)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)
  * [WebSocket Protocol ](../../qlm-license-server/how-to-install-the-qlm-license-server.md#websocket)must be enabled (required for the QLM Portal)

## New Features

### QLM Pro

##### Email Templates

* **New modern design:** All email templates now have a new modern design. For instructions on migrating your existing email templates, see [how to import email template](https://docs.soraco.co/docs/email-framework/email-templates/how-to-import-email-template) .
* **New HTML editor:** A new HTML editor is now available to edit email templates by directly editing HTML code, with a preview window.
* **Date formats per variable:** When using date variables in email templates, you can now include the date format per variable by appending the format to the variable name using a `:` separator. For example, to format the expiration date as `MM/dd/yyyy`, use the variable `%SubscriptionExpiryDate:MM/dd/yyyy%`.

##### License Server Notes&#x20;

You can now associate Notes to your License Server from **Manage Keys / Sites / Notes**. The notes are stored in the DB on the server.

### QLM Ent

##### QLM License Wizard

The QLM License Wizard is now available for the Mac. Please contact us if you are interested in testing the Mac version of the wizard.

##### Scheduled Tasks

Scheduled tasks can now be configured to block an IP address based on specified criteria.

### Bug Fixes

* **QLM Pro**
  * Fixed an issue where the user account type was reset to "Vendor" after a password update.
* **QLM Ent:**
  * &#x20;Fixed an issue in the `ValidateLicenseHttp` method where the method would return a subset of the license information if the license was not activated.
  * Fixed an issue in signature validation of JavaScript applications.
* Miscellaneous bug fixes.

### Documentation

The QLM Documentation has moved to: [https://docs.soraco.co](https://docs.soraco.co)

### Upgrade Procedure

To upgrade to QLM v21, you must first install the QLM Management Console on your client system by running qlmsetup21.exe. To determine if you are eligible for a v21 upgrade, you may contact us or click the About tab.

If we are hosting your QLM License Server, contact us to upgrade the License Server. If you are hosting your own License Server, you can upgrade the License Server as described in the next sections.

**License Server Changes**

The QLM v21 License Server can be installed side-by-side with the QLM v19 or earlier License Server.

**Automated Upgrade**

If you originally installed QLM using **QlmLicenseServerSetup.exe**, running the latest version of **QlmLicenseServerSetup.exe** will automatically install QLM v21 License Server side‑by‑side with your existing QLM v1x installation.

This allows you to upgrade safely without disrupting your current environment.

**New URLs After Installation**

After the QLM v21 License Server is installed, the following URLs will be available\
(replace `localhost` with your server name or domain):

* QLM License Server

```html
http://localhost/Qlm/QlmLicenseServerNetCore/api/v1/QlmApi
```

{% hint style="info" %}
_Note that unlike previous versions of QLM, the URL above will return 404 if invoked as is. If you want to test the URL, you can add PingHttp at the end of the URL. Example: http://localhost/Qlm/QlmLicenseServerNetCore/api/v1/QlmApi/PingHttp_
{% endhint %}

* QLM Self Help

```html
http://localhost/Qlm/QlmCustomerSiteNetCore
```

* QLM Portal

```html
http://localhost/Qlm/QlmPortalNetCore/QlmPortal
```

* QLM Customer Portal:

```html
http://localhost/QlmCustomerPortalNetCore/qlm-portal-app
```

**Backup Before Upgrading (Strongly Recommended)**

Before running the upgrade, **always back up both your QLM site and database**:

* **Site backup**\
  Make a copy of all existing **QLM License Server folders**.
* **Database backup**\
  Perform a standard **SQL Server backup** of the QLM database.

These backups allow you to restore your environment quickly if necessary.

***

**Required Post‑Installation Step: Database Schema Upgrade**

Once the QLM v21 server components are installed, you **must upgrade the database schema**:

1. Launch the **QLM Management Console**
2. Go to the **Manage Keys** tab
3. Click **Sites** and select your site
4. Click **Upgrade DB Schema**

#### Manual Upgrade

**QLM License Server Upgrade**

1. Launch the QLM Management Console
2. Go to the Manage Keys tab, click Sites, select your site, then click Copy and set the name of the v21 License Server
3. In the Primary Site field, set the URL to (replace localhost with the name of your server/domain): http://localhost/Qlm/QlmLicenseServerNetCore/api/v1/QlmApi
4. Go to the Deployment tab and set the information associated with your License Server (see screenshot below)
5. Click "Update Config Files"
6. Copy all the files located in %Public%\Public Documents\Quick License Manager\DeployToServer\ to your server, under the c:\inetpub\wwwroot\Qlm
7. On your server, in IIS, create the Application Pools below. When creating the Application Pool, select the option: No Managed Code.
   1. QlmLicenseServerNetCore (only required if you do no want to redirect from your QLM v1x License Server to the QLM v21 License Server)
   2. QlmCustomerSiteNetCore
   3. QlmPortalNetCore
   4. QlmCustomerPortalNetCore
8. In IIS, expand the Default Web Site node and locate the QLM virtual directory
9. Right mouse click QlmLicenseServerNetCore and select Convert to Application. When prompted to Add the Application, you have 2 options:
   1. If you want to redirect your QLM v1x customers to QLM v21, set the same Application Pool as the one currently used for QLM v1x.
   2. If you do not want to redirect, set the Application Pool to QlmLicenseServerNetCore.
10. Right mouse click QlmCustomerSiteNetCore and select Convert to Application. When prompted to Add the Application, set the Application Pool to QlmCustomerSiteNetCore
11. Right mouse click QlmPortalNetCore and select Convert to Application. When prompted to Add the Application, set the Application Pool to QlmPortalNetCore
12. Right mouse click QlmCustomerPortalNetCore and select Convert to Application. When prompted to Add the Application, set the Application Pool to QlmCustomerPortalNetCore
13. Right mouse click QlmCustomerPortalNetCore /qlm-portal-api and select Convert to Application. When prompted to Add the Application, set the Application Pool to QlmCustomerPortalNetCore
14. Right mouse click QlmCustomerPortalNetCore /qlm-portal-app and select Convert to Application. When prompted to Add the Application, set the Application Pool to QlmCustomerPortalNetCore
15. Once the License Server is updated, start the QLM Management Console, go to Sites and click on Upgrade Database Schema.

<figure><img src="../../.gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

#### Redirection from old URL to new URL

If you are upgrading from QLM v19 or earlier to QLM v21, you can configure the old license server to redirect to the v21 License Server by adding some entries to the QlmLicenseServer\web.config file.

In order to perform the redirect, you must first install the URL Rewrite module which is available [here](https://www.iis.net/downloads/microsoft/url-rewrite).

You must then update the legacy QlmLicenseServer\web.config as follows (note that the system.webserver section exists already so you should just add the relevant URL Rewrite section):

```xml
<system.webServer>
	<!-- Rewrite Rules to redirect to .net core -->
	<rewrite>
		<rules>
			<rule name="Rewrite ASMX to Core API" stopProcessing="true">
				<match url="^qlmservice\.asmx(.*)$" ignoreCase="true" />
				<action type="Rewrite" url="/Qlm/QlmLicenseServerNetCore/api/WebService{R:1}" appendQueryString="true" />
			</rule>
		</rules>
	</rewrite>
</system.webServer>
```

**Important**: when redirecting from an old License server to a v21 license server, the old license server and the v21 license server must use the same Application Pool.

<figure><img src="../../.gitbook/assets/image (67).png" alt=""><figcaption></figcaption></figure>

#### PayPal Integration

The URL to the QLM PayPal integration has changed from:&#x20;

[http://localhost/Qlm/QlmLicenseServer/qlmpaypalipn.aspx<br>](http://localhost/Qlm/QlmLicenseServer/qlmpaypalipn.aspx)

To:&#x20;

[http://localhost/Qlm/QlmLicenseServerNetCore/api/PayPalIpn/notify](http://localhost/Qlm/QlmLicenseServerNetCore/api/v1/PayPalIpn/notify)

#### Disaster Recovery Redirection

The qlmredirect.xml that is used by the QLM Disaster Recovery framework needs to be updated to add new entries for the QLM v21 License Server as per the example below:

```xml
<QlmRedirection>
<activeUrl>https://qlm4.net/qlmdemo/qlmlicenseserver/qlmservice.asmx</activeUrl>
<drUrl>https://qlmdr4.net/qlmdemo/qlmlicenseserver/qlmservice.asmx</drUrl>
<activeNetCoreUrl>https://qlm4.net/qlmdemo/QlmLicenseServerNetCore/api/v1/QlmApi</activeNetCoreUrl>
<drNetCoreUrl>https://qlmdr4.net/qlmdemo/QlmLicenseServerNetCore/api/v1/QlmApi</drNetCoreUrl>
</QlmRedirection>
```



#### Source Code

To upgrade your source code to QLM v21:

* If you are using the QLM License Wizard, you must regenerate the XML Settings file and use the new URL when configuring the wizard.
* You must update your project to reference to QLM v21 binaries.
