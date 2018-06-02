# General

This script works with multiple files to load each account configuration.

The main file used is accounts.ini.
In this, you need to declare your emails accounts.


# IMAP

To use IMAP accounts, you need to declare it in accounts.ini.
Look at the following example:

```
#Configuration example for email accounts
[AccountName]
protocol=IMAP
host=imap.custom.com
port=993
useSSL = true
login = email
password = password
icon=
```

# Gmail APIs

Using Gmail APIs need more file than just accounts.ini

You need to retrieve a client secret from your [Google API Console](https://console.cloud.google.com/apis/)

Please, refer to the official Google documentation to know how to get your OAuth 2.0 client IDs.

Download your Gmail api .json file in your path/to/python/script/UnseenMail/gmail/, rename it to client_secret.json

Insert this lines in your accounts.ini file:

```
[AccountName]
protocol = GmailAPI
icon=
```

At first start, your browser will display the Gmail Authentication Page.

For each Gmail API Account, new credential file is created to store your access.

