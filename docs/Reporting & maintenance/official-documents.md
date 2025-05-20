---
title: Official documents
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
US regulators require all investors to receive certain documents pertaining to their Accounts. The documents must be made available to clients through your application. DriveWealth allows registered counter-parties to brand these documents with their logo and contact details. 
[block:callout]
{
  "type": "warning",
  "body": "The sandbox does not automatically support the generation of statements. If you try to retrieve a statement in the UAT environment you will not get a response. Please contact DriveWealth to enable sandbox dummy statements for testing purposes.",
  "title": "UAT statement generation"
}
[/block]

[block:api-header]
{
  "title": "Trade confirmations"
}
[/block]
A Trade Confirmation is a required notification of a securities transaction. These are made available T+1. The customer must have access to this document prior to the completion of the settlement cycle (T+2).
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f295d3d-tradeconfirms.png",
        "tradeconfirms.png",
        796,
        520,
        "#000000"
      ],
      "caption": "",
      "sizing": "smart",
      "border": true
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Month-end account statements"
}
[/block]
The month-end account statement details a user's activity during a month and is uploaded to the user's accounts on the first weekend of every month; no later than the 10th of the month. Account Statements are typically available the first weekend, monthly.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/996adca-accntstatement.png",
        "accntstatement.png",
        1049,
        770,
        "#000000"
      ],
      "caption": "",
      "border": true
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5bcd8c0-accntStment2.png",
        "accntStment2.png",
        1049,
        770,
        "#000000"
      ],
      "border": true
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Tax documents"
}
[/block]
Read more about tax documents that are generated in the [Tax handling](doc:tax-handling) section.

[block:api-header]
{
  "title": "Retrieving documents"
}
[/block]
Fetching a list of documents available can be done via 3 APIs:
* [List Statements](ref:get_accounts-accountid-statements)
* [List Trade Confirms](ref:get_accounts-accountid-confirms)
* [List Tax Documents](ref:get_accounts-accountid-taxforms)

You can set the date range in the query params of the GET request to retrieve the statements for a given period of time. See the examples below:
[block:code]
{
  "codes": [
    {
      "code": "GET /back-office/accounts/{accountID}/statements?from=2023-01-01&to=2023-02-01\nGET /back-office/accounts/{accountID}/confirms?from=2023-01-01&to=2023-02-01",
      "language": "javascript"
    }
  ]
}
[/block]
In the above examples, the statements for January and February of 2023 will be returned. The response will contain a `displayName` and `fileKey`.
[block:code]
{
  "codes": [
    {
      "code": "Response:\n[\n  {\n    \"displayName\": \"Jun 02, 2017 Trade Confirm\",\n    \"fileKey\": \"2017060201\"\n  },\n  {\n    \"displayName\": \"Jun 26, 2017 Trade Confirm\",\n    \"fileKey\": \"2017062601\"\n  }\n]",
      "language": "javascript"
    }
  ]
}
[/block]
Use the fileKey and accountID to fetch the individual statement URL from the [Statements Endpoint](ref:get_statements-accountid-filekey). The `url` field links the PDF version of the account statement; this is a temporary URL and will expire after 5 minutes. 
[block:code]
{
  "codes": [
    {
      "code": "GET /back-office/statements/{accountID}/{fileKey}\n\nResponse:\n{\n  \"accountID\": \"5a013513-8af1...\",\n  \"url\": \"https://dzb6emi8pracf.cloudfront.net/5a013513....\"\n}",
      "language": "javascript"
    }
  ]
}
[/block]
The above methodology works exactly the same for month-end statements, trade confirmations and tax forms.
[block:api-header]
{
  "title": "Document notifications"
}
[/block]
DriveWealth does not send out direct notifications to customers when these official documents are made available.

You can take advantage of the [Statement Events API](ref:statements-events) in order to receive a notification on your SQS queue when a new document has been made available. That Event can then be consumed and published back out through your platform in any way seen fit.

[block:callout]
{
  "type": "info",
  "body": "Generally when sending a notification to a customer that their document has been made available (like over email), the physical document is not included in that notification to protect customer PII. Instead, a link to the reports section within the platform is given for customers to access.",
  "title": "Statement links"
}
[/block]

[block:api-header]
{
  "title": "Hosted reports"
}
[/block]
DriveWealth additionally offers a Customer Reporting Portal that can be accessed directly through a DriveWealth hosted webpage. If a user were to close their account with you halfway through the year they could still retrieve their documents in the [Customer Reporting Portal](https://client.drivewealth.com/login).

Customers can also update their tax form information through the portal.