### Open Transaction Date
Loads the Admin Setup Form for Transaction Date. This module sets the date of transactions that can be created or modified.

### Global Variables
Loads the Global Variables Form which configures the settings used by the Accounting System v2.

### Backup Database
Loads the Database Backup Form which performs a backup of the current database. This may take some time depending on the size of the database.

### Restore Database from Backup
Loads the Database Restore Form which allows you to restore previously backed-up database. This may not be a feature you will use often but in an event when the server machine was targeted by malicious attacks like viruses or database corruption, it is a good thing to have this. This will also works best if you backup often.

### Members Images Management
Loads the Members Images Management Form which allows you to backup and restore Photos and Signatures of members.
* Images Folder - this is the **Shared Folder Name** that is available in the network. Click the Browse button to search for a shared folder in your network and then click Apply to save your settings
* Backup Folder - this is the location where you want to backup the Photos and Signatures of members. Click the Browse button to locate for a backup folder and then click Backup to copy the images in the backup folder.
* Restore Folder - this is the full path of the Images Folder where the Photos and Signatures of members are located. Below describe the parts of the full path:
  * `\\Server IP\SharedFolder\CONTACTS\IMAGES`

### Update Beginning Balance
Loads the [Update Beginning Balance Form](https://github.com/Jeralane/scco/wiki/Update-Beginning-Balance) which allows you to update Subsidiary Ledger and/or General Ledger beginning balance.

### Unearned Interest from Loans
Loads the [Unearned Interest From Loans Form](https://github.com/Jeralane/scco/wiki/Unearned-Interest-From-Loans) which allows you to post the monthly interest amortization of each active loans.

### Interest on Savings Deposit
Loads the [Interest on Savings Deposit Posting Form](https://github.com/Jeralane/scco/wiki/Interest-on-Savings-Deposit-Posting) which allows you to post the savings deposit interest.

### Dividend Distribution
Loads the [Dividend Distribution Form](https://github.com/Jeralane/scco/wiki/Dividend-Distribution) which allows you to post the regular members dividend.

### Patronage Refund
Loads the [Patronage Refund Processing](https://github.com/Jeralane/scco/wiki/Patronage-Refund-Processing) which allows you to post distributed amount based on members' patronage.

### Financial Report Condition
Loads the [Financial Condition Report Configuration](https://github.com/Jeralane/scco/wiki/Financial-Condition-Report-Configuration) which allows you to modify the layout and content of Financial Report.
NOTE: This feature may no longer be necessary because an improve and more easy to use Financial Report has been added in [General Ledger Reports](https://github.com/Jeralane/scco/wiki/General-Ledger-Reports).