### Table
Chart of Accounts information are kept in the `chart` table. The following describe the columns:

* `ID` - Unique identifier
* `CODE` - Account Code
* `TITLE` - Account Title
* `NATURE` - Debit or Credit
* `CODE_NO` - A grouping code used in Financial Reporting
* `FLOW` - (true/false) Include in Cash Flow Processing
* `SL` - (true/false) Include in Subsidiary Ledger Processing like [Account Verifier - SL](https://github.com/Jeralane/scco/wiki/Account-Verifier-:-SL)
* `CLOSE` - (true/false) Closed Account
* `SCODE` - Schedule Report Code
* `CODE1` - Account Group Code
  * LR - Loan Receivables
  * SA - Savings Account
  * TD - Time Deposit Account
  * SC - Share Capital
  * FPS - Fines, Penalties, Surcharges

### Form
Subsidiary Accounts Management Form is accessible via Initial Setup. The following describes the actions:
* Add - Add new account
* Edit - Edit an existing account
* Delete - Delete and existing account
* Search - Search an account using either Account Code or Account Title
