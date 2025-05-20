---
title: List Account historical Orders
excerpt: >-
  Retrieves a list of Account Orders by accountID. The orders returned are ones
  that have been previously closed, either by being filled or by being canceled.
api:
  file: core-apis.json
  operationId: get_accounts-accountid-reports-order-history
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
  "type": "warning",
  "title": "Limitations",
  "body": "Please note this endpoint can only return data for the last 30 days."
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "Order Status",
  "body": "Click [here](https://developer.drivewealth.com/docs/creating-an-order#general-order-workflow) , to learn more about Order Status values and descriptions."
}
[/block]