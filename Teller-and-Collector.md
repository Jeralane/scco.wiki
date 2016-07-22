This module is primarily intended for Teller and Collectors posting their OR transactions.

## Entry Fields

### OR No.
This field allows you to enter OR number. When this field lost focus event is triggered, the form will query the database to look for a `or` records that matches the OR number entered. The collected data will be displayed in the form.

### Date
This is a read-only field that display the OR date. This automatically sets to user's transaction date if there is no record has been found.

### Code
This is the `MemberCode` of the member. Press `CTRL+F1` to load the Search Member Form.

### Name
This is the `MemberName` of the member.

### Collector
This display the name of the collector or teller who posted the OR transaction. This automatically sets to current user's `CollectorName` if there is no records has been found.

### Particulars
This area allows you to enter itemized transactions
* `AccountCode` - allows you to enter the account code. Press `CTRL+F2` to load the Search Account Form.
* `AccountTitle` - displays the account title
* `Amount` - amount

### Amount in words
The total amount, in words

### Total
The sum of all the amount entered

## Control Panels

### Save/New
Saves the current transactions. This will also proceed to the next OR number if the Skip Automation is checked.

### Back
Navigate to previous OR number

### Next
Navigate to next OR number

### First
Navigate to the first OR number

### Last 
Navigate to last OR nuber

### Print
Shows the OR validation

### Denomination
Allows you to enter the cash and check denomination 

### Cancelled
Marks the current OR as cancelled

### Delete
Deletes the current OR

### Close
Close this form

### DCR - Details
Shows the Daily Collection Report - Details

### DCR - Summary
Shows the Daily Collection Report - Summary

### TD Details
Allows you to enter Time Deposit details. This form will not load if it doesn't find a Time Deposit Accounts in the particaulars.

### Skip Automation
When checked, this form will display the next OR number after the Save/New button has been clicked.