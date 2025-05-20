---
title: Invest in fixed income
description: >-
  Trading fixed income assets is just as straightforward as trading any of the
  other assets in our portfolio.
hidden: false
recipe:
  color: '#ffffff'
  icon: 📈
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


const getDisclosuresOptions = {
  method: "GET",
  headers: generalHeaders,
};

const { disclosures } = (
  await fetch(
    'https://bo-api.drivewealth.io/back-office/disclosures',
    getDisclosuresOptions
  )
).json();


const fi = disclosures.find((dis) => dis.product === 'FIXED_INCOME' && dis.subProduct === 'ALL');
//The URL for the disclosure is in this object.

const customerDisAckOptions = {
  method: 'POST',
  headers: generalHeaders,
  body: {
    disclourseID: fi.disclosureID,
    acknowledged: true,
    signedAt: "2023-10-23T15:07:24.634Z"
  }
}


const acknowledgment = (
  await fetch(
    `https://bo-api.drivewealth.io/back-office/users/${user.id}/acknowledgments`,
    customerDisAckOptions
  )
).json();


const accountOptions = {
  method: 'PATCH',
  headers: generalHeaders,
  body: {
    accountFeatures: {
      fixedIncome: {
        enrolled: true
      }
    }
  }
}

const account = (
  await fetch(
    `https://bo-api.drivewealth.io/back-office/users/${account.id}/acknowledgments`,
    customerDisAckOptions
  )
).json();


const searchDetails = {
  method: 'POST',
  headers: generalHeaders,
  body: {
    field: "spRating",
    operator: "><",
    value1: "A",
    value2: "AAA"
  }
}


const fixedIncomeInstruments = (
  await fetch(
    'https://bo-api.drivewealth.io/back-office/instruments/filter',
    searchDetails
  )
).json();



const instrument = (
  await fetch(
    `https://bo-api.drivewealth.io/back-office/instruments/${fixedIncomeInstruments[0].id}`,
    {
      method: 'GET',
      headers: generalHeaders,
    }
  )
).json();


console.log(instrument);


const depthofbook = (
	await fetch(`https://bo-api.drivewealth.io/back-office/quotes/depth`, 
  {
    method: 'POST',
    headers: generalHeaders,
    body: {
      instrumentID: "f6d3e213-4e6f-4ee3-8a9a-793027c62c57",
      quantity: 3.14,
    }
  }
).json();
  
console.log(depthofbook);

const orderDetails = {
	method: 'POST',
  headers: generalHeaders,
  body: {
    orderType: 'LIMIT',
    side: 'BUY',
    salesCredit: {
      currency: 'USD',
      amount: 2
    },
    accountNo: account.accountNo,
    instrumentID: 'f6d3e213-4e6f-4ee3-8a9a-793027c62c57',
    instrumentType: 'DEBT',
    quantity: 3,
    price: 94.5,
    currency: 'USD'
  }
}

const order = (
  await fetch(
    'https://bo-api.drivewealth.io/back-office/orders',
    orderDetails
  )
).json();



const getOrder = {
  method: 'GET',
  headers: generalHeaders
}


const o = (
  await fetch(
    `https://bo-api.drivewealth.io/back-office/orders/${order.orderID}`,
    getOrder
  )
).json();

console.log(o);

                              




```

```json Response Example
{"success":true}
```

# Assumptions



This recipe assumes fixed income is enabled for customers at the firm level.

This recipe also assumes that there is a customer and customer account already created. For more information on getting started, please see our recipe on [placing your first trade](https://developer.drivewealth.com/apis/recipes).

# Create Session Token

<!-- javascript@1-18 -->

Initiating the process entails generating a session token, which is used in subsequent API requests.

To learn more about tokens, see [here](https://developer.drivewealth.com/apis/reference/post_auth-tokens).

# Retrieve list of disclosure forms

<!-- javascript@28-38 -->

The customer must sign the disclosure agreement for fixed income and you'll need to fetch the list of all available disclosures.

# Filter for specific dislosure url

<!-- javascript@41 -->

Filter for the specific discourse document.

# Customer acknowledges disclosure

<!-- javascript@44-60 -->

Once a customer has had the opportunity to review the disclosure and has agreed; send DriveWealth the acceptance.

# Enable fixed income on customer's account

<!-- javascript@62-80 -->



# Search fixed income assets

<!-- javascript@83-100 -->

Unlike equities, fixed income instruments do not have an easy-to-read symbol identifier. Hence, as a first step, there is a need to be able to screen the universe of fixed income instruments. 

As such, “filter” endpoint will allow searching of fixed-income instruments using attributes like credit rating, maturity date, coupon, etc. 

The following request will screen for all instruments having a S&P credit rating between A and AAA.

# Retrieve Instrument Details

<!-- javascript@104-115 -->

Retrieve reference data of a fixed income instrument.

# Retrieve Instrument Depth of Book

<!-- javascript@117-130 -->

Retrieve live market data of a fixed income instrument.

# Create Order

<!-- javascript@132-156 -->

Create a fixed income order.

# Get Order Details

<!-- javascript@160-173 -->

