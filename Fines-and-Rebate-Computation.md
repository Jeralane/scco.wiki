### Rebate
Loan is settled before the maturity date

    Rebate = (LoanDetails.LoanAmount * interestRatePerDay) * daysBeforeMaturity;

### Fines and Penalty
Loan is overdue

    Interest = (LoanDetails.LoanAmount * interestRatePerDay) * daysOverDue;
    Fines = (LoanBalance * dailyFinesRate) * daysOverDue;

### Required settings
* GlobalSettings.RateOfFines