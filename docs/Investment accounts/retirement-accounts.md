---
title: Retirement accounts
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Retirement accounts are tax advantaged brokerage accounts offered exclusively to US taxpayers each carrying their own limitations and taxing qualifications. Today, DriveWealth supports two types of tax advantaged accounts:

1. **Traditional IRAs** — deposits are tax deductible
2. **Roth IRAs** — deposits are not tax deductible, but assets can grow tax-free and are taxed on withdrawal

Before opening an account, you’ll need to ensure the customer has agreed to the relevant terms by acknowledging that they have read the agreement:
[block:code]
{
  "codes": [
    {
      "code": "PATCH /back-office/users/{userID}\n\n{\n  \"documents\": [\n    {\n      \"type\": \"DISCLOSURES\",\n      \"data\": {\n        \"iraAgreement\": true,\n    }\n  ]\n}\n",
      "language": "json"
    }
  ]
}
[/block]
The customer also must be asked questions regarding backup tax withholding, which can be validated via the User API:
[block:code]
{
  "codes": [
    {
      "code": "PATCH /back-office/users/{userID}\n{\n  \"documents\": [\n    {\n      \"type\": \"PERSONAL_INFO\",\n      \"data\": {\n        \"irsBackupWithholdings\" : true\n      }\n  ]\n}\n",
      "language": "json"
    }
  ]
}
[/block]
Once these steps are completed, opening an Account looks identical to any non-tax-advantaged Account, just with a new management type:
[block:code]
{
  "codes": [
    {
      "code": "POST /back-office/accounts\n\n{\n  \"id\": \"cc07f91b-7ee1-4868-b8fc-823c70a1b932.1550004959393\",\n  \"accountNo\": \"DWZV000062\",\n  \"accountMgmtType\": {\n    \"name\": \"RETIREMENT_ROTH_RIA_MANAGED\",\n    \"description\": \"ROTH RIA Managed Account\"\n  },\n  ...\n}",
      "language": "json"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Contributions"
}
[/block]
While making deposits to a customer’s IRA, DriveWealth's APIs will need to track additional information about which tax year the deposit is for:
[block:code]
{
  "codes": [
    {
      "code": "POST /back-office/funding/deposits\n\n{\n  \"accountNo\": \"DSHC000004\",\n  \"amount\": 101,\n  \"currency\": \"USD\",\n  \"type\": \"ACH_MANUAL\",\n  \"details\": {...},\n  \"iraContribution\": \"PRIOR_YEAR\"\n}\n",
      "language": "json"
    }
  ]
}
[/block]
DriveWealth's APIs will not facilitate the following and a form must be submitted along with the contribution:
* Direct Rollovers — Election Form (Direct Rollover Request) and last monthly statement
* Inherited IRA Plans — Election form (Inherited IRA Account Application) is required to ensure the proper IRS code is applied to the transaction.
   * Spouse beneficiaries may rollover inherited retirement plan assets to their own IRAs or rollover the inherited retirement plan assets to inherited IRAs
* Indirect Rollovers, Transfer, Recharacterization — The last monthly statement from the legacy broker must be physically submitted to DriveWealth as proof of a qualified rollover
   * An election form is required to ensure the proper IRS code is applied to the transaction
[block:api-header]
{
  "title": "Disbursements"
}
[/block]
All retirement account disbursement requests are facilitated through the Withdrawal APIs. Like contributions, disbursements require additional information for DriveWealth to determine if a penalty must be incurred:
[block:code]
{
  "codes": [
    {
      "code": "POST /back-office/funding/redemptions\n{\n    \"accountNo\": \"DSHC000004\",\n    \"amount\": 101,\n    \"currency\": \"USD\",\n    \"type\": \"ACH\",\n    \"details\": {...},\n    \"iraDistribution\": \"PREMATURE\",\n    \"iraTaxWithholdings\": {\n      \"stateTaxPercentage\": 0.01,\n      \"federalTaxPercentage\": 0.1\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]
### Federal tax

Through the Withdrawal API, the customer provides a federal tax withholding election. The customer may elect either no withholding or to withhold an amount of 10% or greater. DriveWealth will withhold the elected amount (deducted from the distribution amount) and remit payment to the IRS.

The withholding amounts will be reported to the IRS and electronically to the customer through Forms 1099R and 5420. Typically, the Forms become available in late February for the relevant tax year. For non-qualified disbursements, it is the Customer's responsibility to file and pay the correct taxes and penalties to the IRS.

### State tax

DriveWealth will not withhold state taxes or penalties. Zero state tax withholding will be reported. It is the Customer's responsibility to file and pay the correct state taxes to the IRS.
[block:api-header]
{
  "title": "Required Minimum Distributions (RMDs)"
}
[/block]
Current IRS rules require Traditional IRA account owners to start withdrawing funds after age 72—specifically beginning by April 1st of the year following the Traditional IRA owner’s 72nd birthday.

All IRA account owners will be mailed an RMD Election Form regarding these requirements.

A customer may take a single, annual lump sum, RMD by using the Redemption API:
[block:code]
{
  "codes": [
    {
      "code": "POST /back-office/accounts/redemptions\n{\n    \"accountNo\": \"DSHC000004\",\n    \"amount\": 10000,\n    \"currency\": \"USD\",\n    \"type\": \"ACH\",\n    \"details\": {...},\n    \"iraDistribution\": \"RMD\",\n    \"iraTaxWithholdings\": {\n\t    \"stateTaxPercentage\": 0.0,\n\t    \"federalTaxPercentage\": 0.0\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]
Alternatively, if the customer chooses a different frequency of payments (e.g. monthly), they must return a signed election form to DriveWealth via mail. DriveWealth will then manually process withdrawals according to the instructions given on the form.

If no election form is returned, and no lump sum withdrawal is created via API in a calendar year, a standard RMD disbursement will be calculated by DriveWealth based on IRS guidelines and the current value of the account, and funds will be withdrawn to a customer’s Linked Bank Account.