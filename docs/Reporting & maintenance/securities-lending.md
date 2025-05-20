---
title: Securities lending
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
**Fully Paid Securities Lending** (FPSL) is a practice in which DriveWealth can lend customers’ securities to other financial institutions. This generates interest revenue which is typically shared with the customer and the partner firm.
[block:callout]
{
  "type": "warning",
  "body": "Securities lending activities increase risks for customers including loss of SIPC protection. Consider these risks before enabling access to this feature.",
  "title": "Associated risks"
}
[/block]
Only customers holding a Cash or LPMA Account are eligible to participate in FPSL. Review [Enabling leverage](doc:enabling-leverage) to learn more about the account types.

Each customer must individually opt in to FPSL, either at account opening, or later. This can be done by first adding a unique digital document to their User, indicating their acceptance of terms:

[block:code]
{
  "codes": [
    {
      "code": "PATCH /back-office/users/{userID}\n{\n     \"documents\" : [\n        {\n            \"type\": \"FPSL_DISCLOSURE\",\n            \"data\": {\n                \"fpslAgreement\": true\n            }\n        }\n     ]\n}",
      "language": "javascript"
    }
  ]
}
[/block]
Then, an Account can be opted in. Each Account for a User can individually choose to participate or not:

[block:code]
{
  "codes": [
    {
      "code": "PATCH /back-office/accounts/{accountID}\n{\n        \"fpslEnrolled\": true\n}",
      "language": "javascript"
    }
  ]
}
[/block]
An Account can be opted-out at any time by reversing the above field.

[block:api-header]
{
  "title": "Receiving loan interest"
}
[/block]
DriveWealth automatically monitors opted-in Accounts and their Positions. When possible, the assets will be loaned to other financial institutions, based on demand and interest rates. The customer can always sell their assets, even if they are on loan.

A unique type of Transaction will be posted to an Account each month for the interest it received. There may be months where no interest is generated, and no Transaction will be created.

[block:code]
{
  "codes": [
    {
      "code": "{\n    \"id\": \"event_b598b88a-b225-4652-b833-ae31ace2e724\",\n    \"type\": \"transactions.created\",\n    \"timestamp\": \"2022-07-26T04:11:54.330847595Z\",\n    \"payload\": {\n        \"accountID\": \"81151531-63ec...\",\n        \"accountNo\": \"ABCD000025\",\n        \"userID\": \"81151531-63ec...\",\n        \"transaction\": {\n            \"accountAmount\": 5,\n            \"accountBalance\": 5,\n            \"comment\": \"FullyPaid Securities Lending Rebate 06/2022\",\n            \"finTranID\": \"JG.dd3530f2-cefb-4350-a828-7dfff776c69d\",\n            \"finTranTypeID\": \"SLIP\",\n\t\t...\n        }\n    }\n}",
      "language": "javascript"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Other effects during a loan"
}
[/block]
Although a customer won’t see in real-time what positions are on loan, they will receive an additional page in their [Month-end Statements](doc:official-documents) Month-end Statement with details like:

  * The date in which the positions were out on loan
  * How much of their positions were on loan
  * The accrued rebate for that date
  * The collateral associated with that position

Additionally, while positions are loaned, customers do not receive dividends directly from the issuer. Instead, the borrowing party receives those dividends, then repays them. In effect, this means a customer with positions on loan receives a **Manufactured Dividend**, which looks very similar to a regular dividend when posted as a Transaction:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"id\": \"event_a1acdf71-17d2-4e38-81ce-871a86374b40\",\n  \"type\": \"transactions.created\",\n  \"timestamp\": \"2022-04-25T19:25:14.711707573Z\",\n  \"payload\": {\n    \"accountID\": \"8c7bebbf-25d1...\",\n    \"accountNo\": \"DWEF000110\",\n    \"userID\": \"b25f0d36-b4e4...\",\n    \"transaction\": {\n      \"accountAmount\": 10.00,\n      \"accountBalance\": 3480.27,\n      \"comment\": \"F Manufactured Dividend, $0.1000/share\",\n      \"finTranID\": \"JG.1cd7606a-7d57...\",\n      \"wlpFinTranTypeID\": \"e8ff5103-ad40...\",\n      \"finTranTypeID\": \"DIVM\",\n      \"instrument\": {\n        \"id\": \"a524e79a-aaac-42c1-acd7-a1a0f8e11cab\",\n        \"symbol\": \"F\",\n        \"name\": \"Ford Motor Co.\"\n      },\n      \"dividend\": {\n        \"type\": \"CASH\",\n        \"amountPerShare\": 0.1000,\n        \"taxCode\": \"NON_TAXABLE\"\n      },\n      ...\n    }\n  }\n}",
      "language": "javascript"
    }
  ]
}
[/block]
The primary difference between a Manufactured Dividend and a regular dividend is a change in tax treatment in some regions.