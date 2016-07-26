Loan Application Module facilitates new loan processing based on some configuration initially set in the [Loan Products](https://github.com/Jeralane/scco/wiki/Loan-Products-Management) module. This module is accessible via [Account Verifier - SL](https://github.com/Jeralane/scco/wiki/Account-Verifier-:-SL)

## User Interface

### Borrower Information Panel
Shows the Member Code, Member Name and address. Initially, the information displayed here is based on the current member information from the Account Verifier - SL module, you may still change the member information by clicking the Search button.

### Loan Details Panel
Here displays the required information needed by the application to generate schedule and computations
* Type of Loan - select either productive or providential which will filter the Loan Product
* Loan Product - select the loan product the member wants to apply. Selecting an item from the Loan Product ComboBox will automatically update the Loan Summary Panel
* Amount - allows you to enter the loan amount the members wants to apply. Initially, the minimum loan amount of the selected loan product is provided.
* Terms - allows you to enter the loan term for this loan. Initially, the minimum loan term of the selected loan product is provided
* Release Date - allows you to enter the release date. This will be also used as the Date Granted data in the loan details.

### Additional Information Panel
* With Collateral - toggle button that determines if the loan is collateralized.
* Notes - allows you to enter some notes, reminder or other information
* Co-Makers - allows you to enter up to 3 co-makers

### Loan Summary Panel
* Annual Interest Rate - Display the Annual Interest Rate of the selected loan product
* Monthly Payment - the computed monthly payment based on loan product configuration
* Total Interest - total interest
* First Payment Date - the date when the member is expected to have his first payment
* Pay-Off Date - the date when the loan should be settled or fully paid

### Loan Amortization Schedule button
Loads a schedule of payment report

### Loan Computation button
Loads the [Loan Computation Form](https://github.com/Jeralane/scco/wiki/Loan-Computation) allowing you to enter additional charges or deductions and then post the entries in Cash Voucher
