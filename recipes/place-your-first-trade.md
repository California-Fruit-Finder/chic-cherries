---
title: Place your first trade
description: >-
  Get started quickly, by creating a customer, creating a trading account and
  placing a trade.
hidden: false
recipe:
  color: '#ffffff'
  icon: 🏎️
---
```javascript app.js
const sessionTokenOptions = {
  method: "POST",
  headers: {
    accept: "application/json",
    "dw-client-app-key": `${yourAppKey}`,
  },
  body: {
    clientID: `${yourClientID}`,
    clientSecret: `${yourclientSecret}`,
  },
};

const session = (
  await fetch(
    "https://bo-api.drivewealth.io/back-office/auth/tokens",
    sessionTokenOptions
  )
).json();


const generalHeaders = {
  accept: "application/json",
  "dw-client-app-key": `${yourAppKey}`,
  "content-type": "application/json",
  authorization: `Bearer  ${session.access_token}`
};

const customerOptions = {
  method: "POST",
  headers: generalHeaders,
  body: {
    userType: "INDIVIDUAL_TRADER",
    documents: [
      {
        type: "BASIC_INFO",
        data: {
          firstName: "Justin",
          lastName: "Smith",
          country: "USA",
          phone: "8005882300",
          emailAddress: "js@dw-test.com",
          language: "en_US",
        },
      },
      {
        type: "IDENTIFICATION_INFO",
        data: {
          value: "111223333",
          type: "SSN",
          citizenship: "USA",
        },
      },
      {
        type: "PERSONAL_INFO",
        data: {
          birthDay: 3,
          birthMonth: 12,
          birthYear: 2000,
          marital: "Single",
          politicallyExposedNames: null,
        },
      },
      {
        type: "ADDRESS_INFO",
        data: {
          street1: "15 Exchange Place",
          city: "Jersey City",
          province: "NJ",
          postalCode: "07302",
        },
      },
      {
        type: "EMPLOYMENT_INFO",
        data: {
          status: "Employed",
          broker: false,
          company: "DriveWealth",
          type: "PROFESSIONAL",
          city: "Jersey City",
          country: "USA",
          position: "CPO",
        },
      },
      {
        type: "INVESTOR_PROFILE_INFO",
        data: {
          investmentObjectives: "Active_DAIly",
          investmentExperience: "None",
          annualIncome: 100000,
          networthLiquid: 58932,
          networthTotal: 485003,
          riskTolerance: "Low",
          fundingSources: ["EMP", "Gambling"],
          transferFrequencyPerMonth: 7,
          transferTotalExpected: 45350,
          investmentHistory12M: 12,
        },
      },
      {
        type: "DISCLOSURES",
        data: {
          termsOfUse: true,
          customerAgreement: true,
          marketDataAgreement: true,
          rule14b: true,
          findersFee: true,
          privacyPolicy: true,
          dataSharing: true,
          signedBy: "Justin Smith",
        },
      },
    ],
  },
};

const customer = (
  await fetch(
    "https://bo-api.drivewealth.io/back-office/users",
    customerOptions
  )
).json();

const accountOptions = {
  method: "POST",
  headers: generalHeaders,
  body: {
    userID: customer.id,
    accountType: "LIVE",
    accountManagementType: "SELF",
    tradingType: "CASH",
    ignoreMarketHoursForTest: true,
    ignoreBuyingPower: true,
  },
};

const account = (
  await fetch(
    "https://bo-api.drivewealth.io/back-office/accounts",
    accountOptions
  )
).json();

const orderOptions = {
  method: "POST",
  headers: generalHeaders,
  body: {
    accountNo: account.accountNo,
    orderType: "MARKET",
    symbol: "SBUX",
    side: "BUY",
    amountCash: 125.5,
  },
};

const order = (
  await fetch("https://bo-api.drivewealth.io/back-office/orders", orderOptions)
).json();

const getOrderOptions = {
  method: "GET",
  headers: generalHeaders,
};

const orderDetails = (
  await fetch(
    `https://bo-api.drivewealth.io/back-office/orders/${getOrderOptions.orderID}`,
    getOrderOptions
  )
).json();
```

# Create Session Token

<!-- javascript@1-18 -->

Initiating the process entails generating a session token, which is used in subsequent API requests.

To learn more about tokens, see [here](/apis/reference/post_auth-tokens).

# Create Customer

<!-- javascript@28-121 -->

The subsequent action involves setting up a customer/user within the system. The customer entity contains details pertaining to the individual who will engage in transactions on the platform.

To learn more about users, see [here](/apis/reference/post_users).

# Create Trading Account

<!-- javascript@123-141 -->

Moving forward, the subsequent action involves establishing a trading account, often referred to as a brokerage account. This designated account will function as the primary account for conducting transactions.

To learn more about accounts, see [here](/apis/reference/post_accounts).

# Create Order

<!-- javascript@143-157 -->

At this point, you're prepared to execute your inaugural trade.

To learn more about order, see [here](/apis/reference/post_orders).

# Get Order Details

<!-- javascript@155-169 -->

Utilizing a GET request on the orders endpoint and providing the orderID as a parameter will retrieve the order's specifics from the platform.

To learn more about order details, see [here](/apis/reference/get_orders-orderid).