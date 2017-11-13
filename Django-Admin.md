# Django admin

The builtin Django admin ui is exposed by default.

> **Note:** If you want to disable this for your instance comment out the admin entry in your projects `urls.py`.

You can use the admin ui to:
* Manage user accounts
* Manage social logins
* Access Silverstrike specific data

## Silverstrike Data exposed in the admin UI
> **CAUTION** Please be careful when you edit data using the admin. There are no checks performed, you have ultimate control and might break your data (Modify it so that it is regarded as being invalid by SilverStrike). Since SilverStrike doesn't check to see if the data is valid, there is no guarantee for anything! 

Currently exposed are:
* Accounts
* Transactions
* Categories
* Recurring Transactions

The most interesting is the Transaction view, because it allows searching and drilldown into dates. This will be implemented in the normal UI in the future, if you want it now, you know where to find it until that happens.