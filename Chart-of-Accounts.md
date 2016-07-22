## Data
Chart of Accounts information are kept in the `chart` table. The following describe the columns:

* `ID` - Unique identifier
* `CODE` - Account Code
* `TITLE` - Account Title
* `NATURE` - D or C which stands for Debit and Credit respectively
* `CODE_NO` - A grouping code used in Financial Reporting
* `FLOW` - Determine whether to include it in Cash Flow Processing
* `SL` - Determine whether to include it in Subsidiary Ledger Processing like [Account Verifier - SL](https://github.com/Jeralane/scco/wiki/Account-Verifier-:-SL)
* `CLOSE` - (true/false) Closed Account
* `SCODE` - Code used by [Schedule of Accounts Report](https://github.com/Jeralane/scco/wiki/Other-Reports#schedule-of-accounts-reports). The following are the default settings:
  * 1 - Schedule of Loans
  * 2 - Schedule of Time Deposits
  * 3 - Schedule of Interest Income from Loans
  * 4 - Schedule of Fines, Penalties, Surcharges
  * 5 - Schedule of Savings Deposit
  * 7 - Schedule of Paid-up Share Capital - Common
  * 8 - Schedule of Loans Receivable - Loans in Litigation
  * 9 - Schedule of Paid-up Share Capital - Preferred
  * 10 - Schedule of Loans Receivable - Restructured
* `CODE1` - Account Group Code
  * LR - Loan Receivables
  * SA - Savings Account
  * TD - Time Deposit Account
  * SC - Share Capital
  * FPS - Fines, Penalties, Surcharges

## User Interface
**Subsidiary Accounts Management Form** is accessible via [Initial Setup](https://github.com/Jeralane/scco/wiki/Initial-Setup). The following describes the actions:
* Add - Add new account
* Edit - Edit an existing account
* Delete - Delete and existing account
* Search - Search an account using either Account Code or Account Title
