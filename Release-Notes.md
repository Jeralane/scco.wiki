v2.19.3.0
- Loan Reconstruction : Be able to use Cash Voucher to save loan reconstruction entries
- Other Reports : Aging of Loans by Loan Type

v2.19.2.1

-   Official Receipt : Ensure Collector Name is retained

v2.19.2.0

-   Initial Setup : Fix Budget Year

v2.19.1.0

-   Improvement : Account Verifier GL : Print Account Details

v2.18.10.0

-   Improvement : Detailed report for Loaning and Non-loaning members

v2.18.9.6

-   Bugfix : Other Reports : Loans Overdue parsing next payment date

v2.18.8.8

-   Journal Voucher : Automate amount and amount in words
-   Loan Notice #4 : Update Header
-   Loan Reports : Expected Collection Report now available

v2.7.1.0723

-   Improvement : Loan Notices - Selectable Accounts
-   New Feature : Reports - Member and Non-Member Loaning Statuses

v2.7.0.0708

-   Account Verifier : Sort Account Summary by Code

v2.6.0.0625

-   Fix bug when refreshing Account Verifier after TD Rollover
-   Code refactoring related to Amount In Words

v2.5.0.0529

-   Fix bug in GL Report template

v2.5.0.0526

-   Allow user to select Dormant Account Database
-   Collector information is now retained when CANCELLED using Voucher Locker
-   Users can now use their preferred GL Report template
    -   Replace or modify the template in My Documents

v2.4.6.0406

-   Dividend Distribution Improvements
    -   Allow analysis before posting
    -   Allow saving processed data
    -   Fix posting date issue on credit side
-   Patronage Refund Processing
    -   Fix posting date issue on credit side

v2.4.5.0327

-   Teller/Collector Form Improvements
    -   Add Member validation
    -   Add Account entries validation
    -   Fix record locking

v2.4.4.0321

-   Patronage Refund Improvements
    -   Improve configuration
    -   Allow analysis before posting
    -   Allow saving processed data

v2.4.3.0316

-   Improvements
    -   Dividend Distribution Processing
        -   Enhance UI
        -   Improve Configuration/Settings
        -   Enhance log messages
    -   Patronage Refund Processing
        -   Enhance UI
        -   Improve Configuration/Settings
        -   Improve analysis/evaluation of entitled members
        -   Enhance log messages (show member's account summary evaluated)

v2.4.2.0307

-   Improvements:
    -   Update Patronage Refund Processing Rule
        -   Loops through regular members
        -   Validate if regular members has existing loans
        -   Use Miscellaneous Income as basis if member has no Interest on Loans
    -   Logs Patronage Refund Processing
    -   Logs Unearned Interest From Loans Processing
    -   Refactor Code for comprehension

v2.4.1.0306

-   Bug Fixes:
    -   Remove time portion of admin date to match user date
    -   Dividend Distribution : New members may earn dividend, but those that have Share Capital
        before but falls below the maintaining balance on the succeeding months will not be entitled
-   Improvements
    -   Add progress window for Unearned Interest From Loans Posting
    -   Interest On Savings Deposit posting checks posting date and confirms processing if it differs
        with the admin date
    -   Voucher Forms : CANCELLED and DELETED vouchers are logged

v2.4.0.0305

-   Tokenizer Feature (Record Locker/Unlocker)
    -   Records prior to current date are locked
    -   Apply record unlocker to vouchers (JV, CV, OR)
    -   Logs unlocked record modification to overrides table
    -   Global Setting are now in the Admin database
    -   Add record locker to Teller Collector Form
    -   Lessen Token expiration from 2 hours to 30 minutes
-   Admin Processing : Progress Indicator For Long Processing Tasks
    -   Dividend Distribution
    -   Patronage Refund
    -   Improve some JV record handling
-   Hotfixes
    -   Members with zero Share Capital (in a month) will not receive dividend
    -   Fix Member Census Report As Of Date not updating

NOTE: Once the global_variables table has been moved to the admin database, previous version may no
longer work correctly. It is strongly advised that the most recent version is installed on each PC.
