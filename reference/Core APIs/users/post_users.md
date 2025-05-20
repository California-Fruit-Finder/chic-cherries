---
title: Create User
excerpt: Creates a User.
api:
  file: core-apis.json
  operationId: post_users
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
A user on the DriveWealth platform can represent one of the following:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        **Individual**
      </td>

      <td style={{ textAlign: "left" }}>
        An individual user represents your customer, who is accessing an investment product with their own funds and assets.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **Partner**
      </td>

      <td style={{ textAlign: "left" }}>
        A partner is an organization that interfaces with DriveWealth. DriveWealth provides brokerage services to help firms fulfill the needs of their individual customers.

        Each Partner is also represented by a single User entity, and is created by DriveWealth.
      </td>
    </tr>
  </tbody>
</Table>
