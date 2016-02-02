* Rebate - loan is settled before the maturity date

    `Rebate = (daysBeforeMaturity * interestRatePerDay) * LoanDetails.LoanAmount;`

* Fines and Penalty - loan is overdue

  `Fines = (LoanBalance * dailyFinesRate) * daysOverDue;`
