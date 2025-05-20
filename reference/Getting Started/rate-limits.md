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

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        EndPoint
      </th>

      <th>
        Limit (requests per second)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        * \*GET\*\* `/auth`
      </td>

      <td>
        2
      </td>
    </tr>

    <tr>
      <td>
        * \*GET, PATCH\*\* `/users/{userID}`
      </td>

      <td>
        100
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/users/{userID}/kyc-status`
      </td>

      <td>
        10
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/users/{userID}/accounts`
      </td>

      <td>
        5
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/users/{userID}/documents`
      </td>

      <td>
        5
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/documents/{documentID}/url`
      </td>

      <td>
        5
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/accounts/search`
      </td>

      <td>
        5
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/accounts/{accountID}/violations`
      </td>

      <td>
        5
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/accounts/transfer`
      </td>

      <td>
        100
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/countries`
      </td>

      <td>
        5
      </td>
    </tr>

    <tr>
      <td>
        * \*GET\*\* `/instruments/{instrumentID}`
      </td>

      <td>
        15
      </td>
    </tr>
  </tbody>
</Table>
