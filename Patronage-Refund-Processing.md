# Patronage Refund Processing
This feature automates the distribution of Patronage Refund for Regular Members patronizing cooperative products.

## STEPS
### Setup PatronageRefundProcessingSettings
This feature has a settings that must be set first before it can perform correctly.
#### PatronageRefundProcessingSettings
* LoanReceivableCodes
  - List of all Loan Receivable account code which are entitled for regular members.
  - Loans are which has Unearned Income amortization
* PaidUpShareCapitalCode 
  - Code of Paid Up Share Capital Account
* InterestIncomeFromLoansCode
  - Code of Interest Income From Loans Account
* InterestRebateCode
  - Code of Interest Rebate Account
* MiscellaneousIncomeCode
  - Code of Miscellaneous Income Account
* PatronageRefundPayableCode  
  - Code of Patronage Refund Payable Account
* UnearnedIncomeCode
  - Code of Unearned Income Account
* ShareCapitalRequiredMinimumBalance
  - Share Capital minimum required balance at the end of the year to be entitled for patronage refund
* JournalVoucher  
  - The Journal Voucher to which the processed data will be posted
  - Provides the voucher number and date information
* AmountAllocated
  - The amount allocated to be divided to entitled members
* CooperativeMemberCode  
  - The Cooperative Code in the member information
* UseMiscellaneousIncome
  - If set to `TRUE`, the process will use the combined totals of Interest Income From Loans and Miscellaneous Income and compare it with the debited Unearned Income per member.
  
### Process
This is where all the processing takes place. All validations and posting are perform in here.
#### Validate Settings Provided
* Make sure all accounts do exist
* Make sure all required data are provided

If all settings are valid, then the process will collect all members having Share Capital account.

#### Check Members Share Capital
* Loop through all members having Share Capital account
* Member is automatically not entitled if balance is less than the `ShareCapitalRequiredMinimumBalance`
#### Check Loan Details
* Collect all loan information per each member
* Member is automatically not entitled if:
  - he/she has no loans
  - all of his/her loans are overdue
#### Check Unearned Income
* Collect total Unearned Income debited per each member.
* Member is automatically not entitled if:
  - he/she has no Unearned Income account
#### Collected Interest Income From Loans
* Collect total Interest Income From Loans credited per each member.
* If `UseMiscellaneousIncome` is set to `TRUE`, will also collect the total Miscellaneous Income credited per each member and will sum it with the Interest Income From Loans credited. (fix for previous Unearned Income Processing issue)
* Compare `Total Unearned Income` debited with:
  - Total Interest Income From Loans : If `Total Unearned Income` equals with `Total Interest Income From Loans`, member will be added to the list of entitled members for patronage refund and will use the `Total Interest Income From Loans` for patronage computation
  - Total Miscellaneous Income : If `UseMiscellaneousIncome` is `TRUE` and if `Total Unearned Income` equals with `Miscellaneous Income`, member will be added to the list of entitled members for patronage refund and will use the `Total Miscellaneous Income` for patronage computation
  - Total Interest Income From Loans + Total Miscellaneous Income : If `UseMiscellaneousIncome` is `TRUE` and if `Total Unearned Income` equals with `Total Interest Income From Loans + Total Miscellaneous Income`, member will be added to the list of entitled members for patronage refund and will use the `Total Interest Income From Loans + Total Miscellaneous Income` for patronage computation
In case none of the condition above is met, the process will use whichever `Total Unearned Income` or `Total Interest Income From Loans` is lower.

