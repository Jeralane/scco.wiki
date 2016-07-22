This module allows user to save Cash Voucher transactions. 

## Data
The data are kept in the `cv` table.

## User Interface

### CV No.
This field displays the Cash Voucher Number. This also facilitates searching transactions based on Cash Voucher Number

### Entry Date
This is a read-only field that displays the date when the transaction was posted

### Record Count
Displays how many items the current Cash Voucher has

### Details Grid
This grid display the following information
* Member ID - Column for Member Code. Press `CTRL+F1` to load the Search Member Form
* Member Name - Read-only column for Member Name
* Acct. Code - Column for Account Code. Press `CTRL+F2` to load the Search Account Form
* Account Title - Read-only column for Account Title
* Debit - Amount being debited
* Credit - Amount being credited
* Check No - Check Number
* WS No - Withdrawal Slip Number

### Summary
* Total Debit
* Total Credit
* Difference - visible if Total Debit and Total Credit are not equal

### New
Increment the current Cash Voucher Number with 1 then refresh the details grid.

### Save
Saves the current entries to the database.

### Delete
Delete all the entries in the current voucher. NOTE: You may delete a single entry by selecting it from the details grid and press the `Delete` key

### Cancelled
Marks the current Cash Voucher as cancelled.

### Print
Loads the report viewer for Cash Voucher

### Report
Loads the [Voucher Report Form](https://github.com/Jeralane/scco/wiki/Voucher-Report) allowing you to print specific reports related to Cash Voucher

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

### Loan Details
Loads the Loan Details Form. NOTE: Selected item must be of type Loan Account and has a Loan Amount

### TD Details
Loads the Time Deposit Details Form. NOTE: Selected item must be of type Time Deposit Account

### Amount In Words
Updates the Amount In Words of the current voucher based on the Debit or Credit Amount of the selected item.

## See Also
* [Savings Deposit Withdrawal](https://github.com/Jeralane/scco/wiki/Savings-Withdrawal)
* [Time Deposit Details](https://github.com/Jeralane/scco/wiki/Time-Deposit-Details)
* [Loan Details](https://github.com/Jeralane/scco/wiki/Loan-Details)

