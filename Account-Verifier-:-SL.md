This module allows you to check member's account summary and detailed transactions.
## Header
The header portion provides general information describe below:
* Member Code and Member Name
* Membership Type and PTTK Membership
* Member's Photo
* Selected Account

## Body
### Summary Grid
The Summary Grid is initially displayed or when [Show Summary](#show-summary) button is clicked. This DataGrid displays the ending balances of each accounts related to current member. Double-click an account to show the Account Details Grid

### Details Grid
The Details Grid is displayed or when [Show Details](#show-details) button is clicked or when you double-click an item in the Summary Grid. This DataGrid displays the detailed transaction of an account related to current member. Double-clicking an item with details will load a module related to that account.

## Control Panel
The Control Panel are the buttons located on the right side of the Main Menu Form. The following describe the features of each buttons:

### Search Member
When clicked, a Search Member Form will be displayed allowing you to select a member either by typing the `MemberCode` or `MemberName` in the Keyword. When you have successfully selected a member, Account Verifier - SL will execute some database command to retrieve the transactions he/she has made. The collected information will be displayed in the Summary Grid.

### Member Info
When clicked, a read-only version of the Member Information Form will be displayed. This allows you to view the more detailed information about the member.

### Show Summary
When clicked, the Summary Grid will be visible, hiding the Details Grid. This also enable buttons related to account summary and disable buttons related to account details.

### Print Summary
When clicked, loads a preview of the Summary of Accounts report.

### Show Details
When clicked, the Details Grid will be visible, hiding the Summary Grid. This also enable buttons related to account details and disable buttons related to account summary.

### Print Details
When clicked, loads a preview of the Details of Account report.

### Savings Deposit
When clicked, shows a [Savings Deposit Form](https://github.com/Jeralane/scco/wiki/Savings-Deposit-Module), allowing you to post a savings deposit transaction. An OR number is provided to speed up transaction. If the current member has no existing savings deposit account, a message will be displayed asking you if you want to use the [Teller and Collector](https://github.com/Jeralane/scco/wiki/Teller-and-Collector) module.

### Withdrawal
When clicked, shows the [Posting Withdrawal Form](https://github.com/Jeralane/scco/wiki/Savings-Withdrawal-Module). This button will only be enabled if the selected account is a Savings Deposit account. See also [How to set Savings Deposit accounts](https://github.com/Jeralane/scco/wiki/Frequently-Asked-Questions#how-to-set-savings-deposit-accounts).

### Time Deposit
When clicked, shows the [Time Deposit Form](https://github.com/Jeralane/scco/wiki/Time-Deposit-Module). This form facilitates posting of Time Deposit transactions

### TD Details
This button is disabled by default. You must be in Account Details of a Time Deposit account to enable this button. Either of these two modules may display:
  * [Time Deposit Details Form](https://github.com/Jeralane/scco/wiki/Time-Deposit-Details-Module) - shows when selected item is a previous Time Deposit detail
  * [Time Deposit Summary Form](https://github.com/Jeralane/scco/wiki/Time-Deposit-Summary-Module) - shows when the selected item is the latest Time Deposit detail 

### Loan Application
This button will load the [Loan Application Form](https://github.com/Jeralane/scco/wiki/Loan-Application-Form). This button is only enabled for member that has privileges to apply loan products.

### Special Loans
This button will load the [Special Loans Form](https://github.com/Jeralane/scco/wiki/Special-Loans-Form). This button is only enabled for member that has privileges to apply special loan products.

### Loan Details
This button will load the [Loan Details Form](https://github.com/Jeralane/scco/wiki/Loans-Details-Form) if the currently selected item in the Details Grid has a `LOAN_AMT`.

### Fines/Rebate
This button will load the [Fines/Rebate Calculator Form](https://github.com/Jeralane/scco/wiki/Fines-Rebate-Calculator-Form). The computation is based on your Transaction Date settings.

### Makers
When clicked, loads a preview of the Makers Report.

### Co-Makers
When clicked, loads a preview of the Co-Makers Report.

### Official Receipt
This button will load the [Teller and Collector Form](https://github.com/Jeralane/scco/wiki/Teller-and-Collector-Form). The computation is based on your Transaction Date settings.


## See Also
* [Chart of Accounts](https://github.com/Jeralane/scco/wiki/Chart-of-Accounts)
* [How to make an account visible in the Account Verifier](https://github.com/Jeralane/scco/wiki/Frequently-Asked-Questions#how-to-make-an-account-visible-in-the-account-verifier)
* [How to set Loan Receivables Accounts](https://github.com/Jeralane/scco/wiki/Frequently-Asked-Questions#how-to-set-loan-receivables-accounts)
* [How to set Savings Deposit Accounts](https://github.com/Jeralane/scco/wiki/Frequently-Asked-Questions#how-to-set-savings-deposit-accounts)
* [How to set Time Deposit Accounts](https://github.com/Jeralane/scco/wiki/Frequently-Asked-Questions#how-to-set-time-deposit-accounts)