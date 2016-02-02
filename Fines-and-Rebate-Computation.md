* Rebate - loan is settled before the maturity date

  `Rebate = (daysBeforeMaturity * interestRatePerDay) * LoanDetails.LoanAmount;`

* Fines and Penalty - loan is overdue:

    `Interest = (daysOverDue * interestRatePerDay) * LoanDetails.LoanAmount;
    Fines = (LoanBalance * dailyFinesRate) * daysOverDue;`



***
Remarks: dailyFinesRate is computed as:

    FinesRatePerMonth = GlobalSettings.RateOfFines / 12;
    decimal dailyFinesRate = (FinesRatePerMonth*12)/totalDaysInYear;