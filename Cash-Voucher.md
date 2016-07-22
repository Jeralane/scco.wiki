This module allows user to save Cash Voucher transactions. 

## Data
The data are kept in the `cv` table.

## Form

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



