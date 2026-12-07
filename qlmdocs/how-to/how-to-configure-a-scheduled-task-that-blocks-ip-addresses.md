---
description: Requires QLM Ent 21.0
---

# How to configure a scheduled task that blocks IP addresses

### Overview

If you suspect illegal activity on your License Server, you can automate blocking IP addresses using QLM's scheduled tasks and searches.

The first step is to identify a pattern for the illegal activity. Once the pattern is identified, you create a scheduled task that searches for the pattern and blocks the IP address of the initiator.

For example, you might detect a pattern in the QLM event log that consistently attempts to request a trial license with a similar pattern, say a URL that looks like:

[https://qlm4.net/qlmdemo/QlmCustomerSiteNetCore/QlmRegistrationForm?is\_args=my\_trial\&is\_affiliateid=google%20UNION%20ALL%20SELECT%20NULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL](https://qlm4.net/qlmdemo/QlmCustomerSiteNetCore/QlmRegistrationForm?is_args=my_trial\&is_affiliateid=google%20UNION%20ALL%20SELECT%20NULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL--)

Here, the initiator is trying to use SQL injection to extract data from the server.

### Create a search

The first step is to create a search that identifies these records in the QLM Event Log as follows:

* Go to the Manage Keys tab in the QLM Management Console
* Click the Search drop down and select Edit searches
* Click Add then set the following values:
  * Name: QLM.EventLog.Pattern
  * Table: EventLog
  * SQL: (Details like '%UNION%' or Details like '%SELECT%' OR Details like '%EXTRACTVALUE%' OR Details like '%CONCAT%') and LoggedDate > \[date]
* Click OK

<figure><img src="../.gitbook/assets/image (122).png" alt=""><figcaption></figcaption></figure>

### Create a scheduled task

Next, we need to create a scheduled task that triggers the search and blocks the IP.

* Go to the Manage Keys tab in the QLM Management Console
* Click Scheduled Tasks
* Click Add to add a new task then set the following fields:
  * Name: Block IP
  * License Server: \<select your server>
  * Search: QLM.EventLog.Pattern
  * Run Every: 60 minutes
  * On the Block IPs tab, set the following fields:
    * Check the Enable Block IPs checkbox
    * Max IPs per event: 1
    * Check "server notes"
    * Sprcify the mail server and recipients
    * Set the email template to: Vendor.BlockedIPs
    * Add your own IP addresses to the White List of IPs to avoid being blocked

<figure><img src="../.gitbook/assets/image (123).png" alt=""><figcaption></figcaption></figure>

With the configuration above, the task will run every 60 minutes. If the search criteria are met, the IPs that were detected are blocked. Since MaxIPs per event is set to 1, QLM will block just one IP every time the task is executed. This is to avoid blocking too many IPs if your criteria are not narrow enough. Additionally, when IPs are blocked the following actions are taken:

* An email is sent to the specified recipient
* An Audit Trail record is added to the server
* A server note is added to the Server Notes, accessible from Manage Keys / Sites / Notes
