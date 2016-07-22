This module allows user to save Official Receipt transactions. 

## Data
The data are kept in the `or` table.

## User Interface

### OR No.
This field displays the Official Receipt Number. This also facilitates searching transactions based on Official Receipt Number

### Entry Date
This is a read-only field that displays the date when the transaction was posted

### Collector
The collector name posted the transaction

### Record Count
Displays how many items the current Official Receipt has

### Details Grid
This grid display the following information
* Member ID - Column for Member Code. Press `CTRL+F1` to load the Search Member Form
* Member Name - Read-only column for Member Name
* Acct. Code - Column for Account Code. Press `CTRL+F2` to load the Search Account Form
* Account Title - Read-only column for Account Title
* Debit - Amount being debited
* Credit - Amount being credited
* Check No - Check Number

### Summary
* Total Debit
* Total Credit
* Difference - visible if Total Debit and Total Credit are not equal

### New
Increment the current Official Receipt Number with 1 then refresh the details grid.

### Save
Saves the current entries to the database.

### Delete
Delete all the entries in the current voucher. NOTE: You may delete a single entry by selecting it from the details grid and press the `Delete` key

### Cancelled
Marks the current Official Receipt as cancelled.

### Print
Loads the report viewer for Official Receipt

### Report
Loads the [Voucher Report Form](https://github.com/Jeralane/scco/wiki/Voucher-Report) allowing you to print specific reports related to Official Receipt

### Help
Opens the help information related to this module. NOTE: You must be connected to the internet

### Explanation
Loads the Voucher Explanation Form that contains information about the current transaction

### Previous
Navigate to previous voucher

### Next
Navigate to next voucher

### First
Navigate to first voucher

### Last
Navigate to last voucher

### Denomination
Loads the Cash and Check Breakdown Form. NOTE: Selected item must be of type Cash on Hand Account

### TD Details
Loads the Time Deposit Details Form. NOTE: Selected item must be of type Time Deposit Account

### Amount In Words
Updates the Amount In Words of the current voucher based on the Debit or Credit Amount of the selected item.

## See Also
* [Time Deposit Details](https://github.com/Jeralane/scco/wiki/Time-Deposit-Details)