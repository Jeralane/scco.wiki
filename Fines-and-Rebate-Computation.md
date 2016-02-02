* Rebate - loan is settled before the maturity date
  `Rebate = (daysBeforeMaturity * interestRatePerDay) * LoanDetails.LoanAmount;`

* Fines and Penalty - loan is overdue
  `var daysOverDue = (int) ProcessDate.Subtract(LoanDetails.MaturityDate).TotalDays;
   Fines = (LoanBalance * dailyFinesRate) * daysOverDue;`
