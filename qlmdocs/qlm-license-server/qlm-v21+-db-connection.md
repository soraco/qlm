# QLM v21+ DB Connection

As of QLM v21, for security reasons, a new connection string is required when performing a DB schema upgrade.

When upgrading from an earlier version of QLM to QLM v21, you should perform the following steps:

### Create a new SQL Login

* Locate the sql.createuser.sql script in %Public%\Documents\Quick License Manager\DeployToServer\QlmLicenseServerNetCore\Db
* In that script, replace \<SET\_ELEVATED\_PASSWORD> with a password of your choice
* Run the script on your SQL Server

### Update your appsettings.json

Next, you need to update the QlmLicenseServerNetCore/appsettings.json as follows:

* In the ConnectionStrings section, duplicate the DefaultConnection row then rename DefaultConnection to UpgradeConnection
* In the UpgradeConnection row:
  * Set the User Id value to: qlm\_upgrade
  * Set the password to the value specified above



