# Database Models

In this page you can find documentation on how the data is structured and what the convention behind the values are.

## Account
| Attribute | Type | Notes |
| --------- | ---- | ----- |
| name | 64 chars | The name of the account |
| account_type | Integer | Can be one of `Personal`, `Revenue`, `Expense` or `System`. Currently there should only be one System account |
| active | boolean | whether or not the account is shown in forms, etc. |
| last_modified | datetime | the last time the attributes of the account changed, to be used in future for synchronization |
| show_on_dashboard | boolean | Whether or not to include the account in the account listing on the dashboard |


## Category
| Attribute | Type | Notes |
| --------- | ---- | ----- |
| name | 64 chars | The name of the category |
| last_modified | datetime | the last time the attributes of the category changed, to be used in future for synchronization |

## Recurring Transaction
| Attribute | Type | Notes |
| --------- | ---- | ----- |
| title | 64 chars | Title of the transaction |
| amount | DecimalField |  |
| date | date | the date of the next time the transaction is due |
| src | [Account](#account) | |
| dst | [Account](#account) | |
| recurrence | Integer | |
| transaction_type | [Transaction Type](#transaction-type) | |
| category | [Category](#category) | |


## Transaction
| Attribute | Type | Notes |
| --------- | ---- | ----- |
| title | 64 chars | Title of the transaction |
| date | date | the date when the transaction happened |
| recurrence | [Recurring Transaction](#recurring-transaction) | `NULL` if the transaction is not associated with a recurring transaction |
| transaction_type | [Transaction Type](#transaction-type) | |
| notes | Text | |


## Split
| Attribute | Type | Notes |
| --------- | ---- | ----- |
| title | 64 chars | Title of the split, if the transaction is a simple transaction, it should match the title of the transaction |
| amount | DecimalField | the change according to the src account. A positive amount is a deposit into the account, a negative is a withdrawal from the account  |
| date | date | date the transaction was registered in the source account |
| src | [Account](#account) | |
| dst | [Account](#account) | |
| category | [Category](#category) | |
