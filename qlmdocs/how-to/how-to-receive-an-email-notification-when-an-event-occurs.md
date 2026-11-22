---
description: Requires QLM v20.1.337.1
---

# How to receive an email notification when an event occurs

To monitor a specific event in the QLM event log and receive an email notification when this event occurs, follow the procedure below:

### Create a search for the required event

* Launch the QLM Management Console
* Go to the Manage Keys tab
* Click the Search dropdown then select Edit Searches
* Click Add to add a new search
* In the Geheral tab, set the following fields:
  * Name: QLM Event Log (or any name of your choice)
  * Favorite: Unchecked
  * Table: Event Log
  * SQL (replace all the values as needed):&#x20;

{% code overflow="wrap" %}
```sql
((EventID=100 and Source='QlmDbUtils' and Category='GetDataSet' and Type=1)
) and LoggedDate > [date]
```
{% endcode %}

* Click OK

<figure><img src="../.gitbook/assets/image (116).png" alt=""><figcaption></figcaption></figure>

### Create a Schedule Task that sends an email notification

* Launch the QLM Management Console
* Go to the Manage Keys tab
* Click Scheduled Tasks
* Click Add to add a new scheduled task
* Set the following fields:
  * Name: QLM Event Log (or any name of your choice)
  * License Server: \<your license server>
  * Search: QLM Event Log (the search created above)
  * Run Every: 1 Days
  * In the Email tab:
    * Send Mail to: \<leave empty>
    * Cc: \<your email address>
    * Subject: QLM Event Log Notification (or anu subject of your choice)
    * Email Profile: \<the email server you configured>
    * Email Account: \<the email account you configured>
    * Email Template: Vendor.EventLog

<figure><img src="../.gitbook/assets/image (117).png" alt=""><figcaption></figcaption></figure>

With the configuration above, you will receive a daily email if the event that you are looking for was logged in the QLM Event Log on the server.
