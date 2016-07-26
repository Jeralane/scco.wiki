Loan Products Management is accessible via [Initial Setup](https://github.com/Jeralane/scco/wiki/Initial-Setup). This module allows you to configure you Loan Products and their corresponding terms, rates, charges and deductions. This module is essential to the [Loan Application Module](https://github.com/Jeralane/scco/wiki/Loan-Application) which facilitates loan computation.

## Data
Information in the Loan Products Maintenance is kept in the `loan_products` table. The following describe the columns:
* `ID` - Unique identifier
* `Name` - The Name or description of the loan product
* `ProductCode` - The Account Code of the Loan Receivable account
* `MinimumTerm` - The minimum term available in months
* `MaximumTerm` - The maximum term available in months
* `AnnualInterestRate` - Annual interest rate
* `ModeOfPayment` - Daily, Weekly, Semi-Monthly or Monthly payments
* `LoanType` - Productive or Providential loan
* `MinimumLoanableAmount` - Minimum amount the loan can provide
* `MaximumLoanableAmount` - Maximum amount the loan can provide
* `ShareRetentionRate` - Share Retention rate

`loan_products` has associate tables. These are:

`loan_charges` - this table contains records for loan charges
* `ID` - Unique identifier
* `LoanProductId` - Unique identifier of the the LoanProduct
* `AccountCode` - Account code to be paid
* `Rate` - Rate to be charged relative from loan amount

`loan_deductions` - this tables contains records for loan deductions
* `ID` - Unique identifier
* `LoanProductId` - Unique identifier of the the LoanProduct
* `AccountCode` - Account code to be paid
* `Amount` - Amount to be paid

## User Interface
Loan Products Maintenance Form allows you to perform record maintenance for loan products.

### Search Box
This control allows you to filter Loan Products displayed in the Loan Product List

### Loan Product List
Display loan product items, showing the loan product name and summary of amount that it provides. The icon is automatically displayed based on the [Product Image](https://github.com/Jeralane/scco/wiki/Products-Image).

### Description
A unique name that describe the loan product

### Product Code
The Account Code of the Loan Receivable

### Type of Loan
Productive or Providential

### Annual Interest Rate
Loan annual interest rate

### Share Retention Rate
Rate for share retention relation to loan amount

### Mode of Payment
Daily, Weekly, Semi-Monthly or Monthly payment

### Terms Range
Minimum and Maximum loan term

### Loanable Amount
Minimum and maximum amount can be applied

### Add button
Loads the Add new Loan Product Form, that validates the uniqueness of the description (Name) of the new loan product you wish to add.

### Edit button
Allows you to edit the selected loan product from the list.

### Delete button
Allows you to delete the currently selected loan product.





