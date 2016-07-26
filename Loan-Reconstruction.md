This modules facilitates loan reconstruction. Before these module can be used, this module will check if [Loan Reconstruction Settings](https://github.com/Jeralane/scco/wiki/Loan-Reconstruction-Setup) are set.

## Paid-Interest Loan Reconstruction
This module is available in the Loan Details Form from the [Account Verifier - SL](https://github.com/Jeralane/scco/wiki/Account-Verifier-:-SL) module.

## User Interface

### Loan Balance
The remaining balance of the loan. Initially this value is provided if this module detected there are no payments received. If this module found a payment, a form will be displayed allowing you to enter the loan balance before the payment for interest has been made.

### Charges and Other Deductions
This panel displays items for the following:
* Charges based on the loan product
* Deductions based on the loan product
* Fines and Penalty
* Senior Members Assistance Program

These items may be changed if the loan applied is a regular loan or special loans (Go Negosyo, COOP Purchase Order) which has different computation.

* Add button - allows you enter charges not found in the the list
* Remove button - allows you to remove an item from the list
* Total Charges - display the total amount for charges and other deductions

### Change Loan Product
Allows you to set a different loan product to meet some requirements like loan terms, loanable amount, etc.

### OR Number
Allows you to enter the OR Number used to pay the interest (and other charges) for reconstructing this loan. The OR number will be included in the explanation of the loan details when this loan reconstruction is posted

### OR Posting
Allows you to post the interest computation in OR if not yet been done.

### Loan Details Panel
Display the loan details information.
* Loan Amount
* Terms - changing this will also update the Charges and Other Deductions
* Date Granted - allows you to set granted date other than the current transaction date 
* Maturity Date - read-only, automatically updates based on date granted and terms
* Interest Rate - loan interest rate based on loan product
* Interest Amount - the computed interest 
* Payment - monthly payment
* Co-Makers - allows you to provided com-makers

### Refresh button
Tries to recalculate charges and deduction, and updates loan details

### Reconstruct button
Loads the Post Journal Voucher Form which allows you to post the loan reconstruction details in a Journal Voucher.

## Add-On Interest Loan Reconstruction
This module is very much similar to Paid-Interest Loan Reconstruction except that it does not check for any payment. It automatically assumes that the end balance of the loan is the amount to be reconstructed. It does not require an OR number. Upon posting, the Charges and Deductions are added to the loan (computation is still based on the loan amount)