---
title: Rate limits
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
DriveWealth imposes rate limits via the `dw-client-app-key` which is an integrator's unique identifier.  Production and Sandbox have different limited read below for more details.

## Sandbox

In order to protect sandbox stability DriveWealth imposes a rate limit of **5 requests per second**. It's common for partners to prepare for production style events by load testing their systems, with the DriveWealth API running in sandbox as part of it. We generally discourage this practice without notification to DriveWealth because API limits are lower in sandbox, so the load test is likely to hit limits that it wouldn't hit in production. 

## Production

*As of: January 1, 2022*

DriveWealth imposes rate limits on specific endpoints that are high latency/low throughput, or those that otherwise don't make sense to be called numerous times per second. The below table defines these limits:
[block:parameters]
{
  "data": {
    "h-1": "Limit (requests per second)",
    "h-0": "EndPoint",
    "0-0": "**GET** `/auth`",
    "0-1": "2",
    "1-0": "**GET, PATCH** `/users/{userID}`",
    "1-1": "100",
    "2-0": "**GET** `/users/{userID}/kyc-status`",
    "2-1": "10",
    "3-0": "**GET** `/users/{userID}/accounts`",
    "3-1": "5",
    "4-0": "**GET** `/users/{userID}/documents`",
    "4-1": "5",
    "5-0": "**GET** `/documents/{documentID}/url`",
    "5-1": "5",
    "6-0": "**GET** `/accounts/search`",
    "6-1": "5",
    "7-0": "**GET** `/accounts/{accountID}/violations`",
    "8-0": "**GET** `/accounts/transfer`",
    "7-1": "5",
    "8-1": "100",
    "9-0": "**GET** `/countries`",
    "9-1": "5",
    "10-0": "**GET** `/instruments/{instrumentID}`",
    "10-1": "15"
  },
  "cols": 2,
  "rows": 11
}
[/block]