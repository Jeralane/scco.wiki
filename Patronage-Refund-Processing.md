## Patronage Refund Processing
This feature automates the distribution of Patronage Refund for Regular Members patronizing cooperative products.

### Setting Up
This feature has a settings that must be set first before it can perform correctly.
#### PatronageRefundProcessingSettings
* `LoanReceivableCodes`
  - List of all Loan Receivable account code which are entitled for regular members.
  - Loans are which has Unearned Income amortization
* `PaidUpShareCapitalCode `
  - Code of Paid Up Share Capital Account
* `InterestIncomeFromLoansCode`
  - Code of Interest Income From Loans Account
* `InterestRebateCode`
  - Code of Interest Rebate Account
* `MiscellaneousIncomeCode`
  - Code of Miscellaneous Income Account
* `PatronageRefundPayableCode  `
  - Code of Patronage Refund Payable Account
* `UnearnedIncomeCode`
  - Code of Unearned Income Account
* `ShareCapitalRequiredMinimumBalance`
  - Share Capital minimum required balance at the end of the year to be entitled for patronage refund
* `JournalVoucher  `
  - The Journal Voucher to which the processed data will be posted
  - Provides the voucher number and date information
* `AmountAllocated`
  - The amount allocated to be divided to entitled members
* `CooperativeMemberCode  `
  - The Cooperative Code in the member information
* `UseMiscellaneousIncome`
  - If set to `TRUE`, the process will use the combined totals of Interest Income From Loans and Miscellaneous Income and compare it with the debited Unearned Income per member.
  
### Processing
This is where all the processing takes place. All validations and posting are perform in here.

#### Validate Settings Provided
After the user has entered all the required data, `AS` will check if all accounts do exist and all required data are provided.

If all settings are valid, then the process will collect all members having Share Capital account.

#### Check Members Share Capital
Share Capital is the most essential account of a member as it is the basis of his/her privileges and benefits. If the member does not meet the required `ShareCapitalRequiredMinimumBalance` at the last day of previous year, he/she is automatically not entitled for Patronage Refund.

#### Check Loan Details
To determine if a member does really patronizing the cooperative products, we must ensure that he has applied for any loan products for regular members. Member is automatically not entitled if he/she has no loans or all of his/her loans are overdue.

#### Check Unearned Income
Since Interest Income from Loans is being amortized, we must check if a member has an `Unearned Income` account. Member is automatically not entitled for Patronage Refund if he/she does not have this account.

#### Collect Interest Income From Loans (and Miscellaneous Income) Per Member
Interest Income From Loans is the basis of Patronage Refund processing. So we must collect member's Interest Income From Loans credit to his/her account. If `UseMiscellaneousIncome` is set to `TRUE`, will also collect the total Miscellaneous Income and will sum it with the Interest Income From Loans credited. (fix for previous Unearned Income Processing issue)

Next step is to compare `Total Unearned Income` debited with Total Interest Income From Loans (plus `Total Unearned Income` `UseMiscellaneousIncome` is `TRUE`). If comparing these accounts show discrepancy, the account with lower balance will be used in the Patronage Refund computation.
* `Unearned Income == Interest Income From Loans` -> use Interest Income From Loans
* `Unearned Income == Miscellaneous Income` -> use Miscellaneous Income
* `Unearned Income == (Interest Income From Loans + Miscellaneous Income)` -> use combined Interest Income From Loans and Miscellaneous Income
* Otherwise, use whichever account is lower between `Unearned Income or (Interest Income From Loans + Miscellaneous Income)`, but provide a `WARN` in the log file for user to manually investigate or resolve it.

### Log File
A log file is created for every processing done. It provides information why the member is entitled or not in the Patronage Refund distribution. It is very useful to look at it after the processing is done.