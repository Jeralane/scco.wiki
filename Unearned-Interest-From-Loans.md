## Summary
Gets the monthly amortization of "Unearned Interest from Loans" per current or non-settled loan. Then it will be posted in a Journal Voucher:
* Debit: Unearned Interest
* Credit - Interest on Loan / Miscellaneous Income if Associate Member

## User Interface

### Details Grid
Display a list of members and their applied loans subject for processing.
* Flag - when checked, will process that record, otherwise ignore it.
* Member Code - Unique identifier of the member
* Member Name - Name of the member
* Account Code - Code of the loan applied
* Account Title - Name of the loan applied
* Ending Balance - Loan balance as of processing date
* Interest Amortization - Loan interest monthly amortization
* Document Date - Date when the loan was posted
* Document Type - Document which the loan was posted
* Document No - Reference number
* Maturity Date - Loan maturity date

### Setup Button
Loads the Unearned Interest From Loans Posting Setup Form which allows you to configure the following:
* Code of Paid Up Share Capital
* Share Capital Minimum Required Balance
* Code of Unearned Income
* Code of Interest Income From Loans
* Code of Miscellaneous Income
These settings are used to determine if the items displayed in the grid will be posted and properly set the accounts.

### Refresh Button
Performs the database query collecting share capital balances and loan information. The data collected were then displayed in the data grid.

### Post Button
Loads the Post Journal Voucher Form where you can post the selected items in the data grid. The following are the data you may need to provide.
* Journal Voucher No
* Posting Date







