---
title: Showing historical charts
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
A key feature of any investing platform is displaying a historical chart of a selected security. DriveWealth provides historical data in pipe delineated form, based on the time and compression range indicated in the API request. 

For example, retrieving daily pricing details over the last 30 trading days for an asset would be requested in the following manner:

[block:code]
{
  "codes": [
    {
      "code": "GET /back-office/bars?instrumentID=675cc7c2-e24b-42fa-9d1f-4b3a97ae8d2f&tradingDays=30\n{\n  \"instrumentID\": \"675cc7c2-e24b-42fa-9d1f-4b3a97ae8d2f\",\n  \"compression\": 0,\n  \"dateStart\": \"2022-12-06T00:00:00Z\",\n  \"dateEnd\": \"2023-01-16T23:59:59Z\",\n  \"data\": \"2022-12-06T20:00:00Z,8.8,8.8,8.8,8.8,182|2022-12-10T19:43:00Z,8.96,8.96,8.96,8.96,100|.....|2023-01-17T19:59:00Z,8.96,8.96,8.95,8.95,210|\"\n}",
      "language": "javascript"
    }
  ]
}
[/block]
The `data` always follows the same structure and is what should be utilized to build a chart: {timestamp}, open, high, low, close, volume). When consuming the data it’s generally recommended to plot the chart given the `close` price of that given day.
[block:api-header]
{
  "title": "Choosing different compressions"
}
[/block]
To determine which compression value to use will depend on what timeframe your user wants displayed. For example, if a user wants to see how a particular security did for a single day, use a smaller compression value, like 5 minutes or even 1 minute. When a user views a longer time frame, like one week, using a 30 minute or 1 hour compression rate is more suitable. The lower the compression value the more data you will receive for a given period. 

Use the following table to determine which compression value is used most commonly:
[block:parameters]
{
  "data": {
    "h-0": "Compression Value",
    "h-1": "Time Increment",
    "0-0": "0",
    "1-0": "1",
    "2-0": "4",
    "3-0": "8",
    "4-0": "9",
    "5-0": "10",
    "0-1": "1 Day",
    "1-1": "1 Minute",
    "2-1": "5 Minutes",
    "3-1": "30 Minutes",
    "4-1": "1 Hour",
    "5-1": "1 Week"
  },
  "cols": 2,
  "rows": 6
}
[/block]