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

```javascript
GET /back-office/bars?instrumentID=675cc7c2-e24b-42fa-9d1f-4b3a97ae8d2f&tradingDays=30
{
  "instrumentID": "675cc7c2-e24b-42fa-9d1f-4b3a97ae8d2f",
  "compression": 0,
  "dateStart": "2022-12-06T00:00:00Z",
  "dateEnd": "2023-01-16T23:59:59Z",
  "data": "2022-12-06T20:00:00Z,8.8,8.8,8.8,8.8,182|2022-12-10T19:43:00Z,8.96,8.96,8.96,8.96,100|.....|2023-01-17T19:59:00Z,8.96,8.96,8.95,8.95,210|"
}
```

The `data` always follows the same structure and is what should be utilized to build a chart: \{timestamp}, open, high, low, close, volume). When consuming the data it’s generally recommended to plot the chart given the `close` price of that given day.

## Choosing different compressions

To determine which compression value to use will depend on what timeframe your user wants displayed. For example, if a user wants to see how a particular security did for a single day, use a smaller compression value, like 5 minutes or even 1 minute. When a user views a longer time frame, like one week, using a 30 minute or 1 hour compression rate is more suitable. The lower the compression value the more data you will receive for a given period. 

Use the following table to determine which compression value is used most commonly:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Compression Value
      </th>

      <th>
        Time Increment
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        0
      </td>

      <td>
        1 Day
      </td>
    </tr>

    <tr>
      <td>
        1
      </td>

      <td>
        1 Minute
      </td>
    </tr>

    <tr>
      <td>
        4
      </td>

      <td>
        5 Minutes
      </td>
    </tr>

    <tr>
      <td>
        8
      </td>

      <td>
        30 Minutes
      </td>
    </tr>

    <tr>
      <td>
        9
      </td>

      <td>
        1 Hour
      </td>
    </tr>

    <tr>
      <td>
        10
      </td>

      <td>
        1 Week
      </td>
    </tr>
  </tbody>
</Table>
