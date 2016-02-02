### Rebate
Loan is settled before the maturity date

    Rebate = (daysBeforeMaturity * interestRatePerDay) * LoanDetails.LoanAmount;

### Fines and Penalty
Loan is overdue

    Interest = (daysOverDue * interestRatePerDay) * LoanDetails.LoanAmount;
    Fines = (LoanBalance * dailyFinesRate) * daysOverDue;`

### Required settings:
* GlobalSettings.RateOfFines