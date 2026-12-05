# Reset Password Page

The QLM Reset Password page allows users to reset their QLM user account password.

The URL of the reset password page is typically (replace qlm4.net/qlmdemo as needed): [https://qlm4.net/qlmdemo/QlmCustomersiteNetCore/QlmResetPassword](https://qlm4.net/qlmdemo/QlmCustomersitenetcore/QlmResetPassword)

The reset password page is automatically invoked when trying to reset a password from the QLM Portal or the QLM Customer Portal.

In order to use to reset password page, you must set the [Server Property](../../qlm-license-server/server-properties.md): server configuration / customerSiteUrl to the URL to the QlmCustomerSite. Example: https://qlm4.net/qlmdemo/QlmCustomerSiteNetCore

The email template used to send the password reset link is called Customer.PasswordResetEmail

<figure><img src="../../.gitbook/assets/image (121).png" alt=""><figcaption></figcaption></figure>

After submitting the password reset request, you will receive an email with a link to reset the password.

<figure><img src="../../.gitbook/assets/image (120).png" alt=""><figcaption></figcaption></figure>
