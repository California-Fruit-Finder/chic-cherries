---
title: List Account Transactions
excerpt: Retrieves a list of Account Transactions by accountID.
api:
  file: core-apis.json
  operationId: get_accounts-accountid-transactions
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:callout]
{
  "type": "info",
  "body": "This API facilitates pagination to help manage accounts with numerous transactions. To return paginated results you will need to include the query parameters `limit`, `offset`, and `direction`.",
  "title": "Pagination"
}
[/block]