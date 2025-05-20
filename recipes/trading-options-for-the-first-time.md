---
title: Trading options for the first time
description: Commence options trading through a series of API requests.
hidden: false
recipe:
  color: '#ffffff'
  icon: 💡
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

const optionsChain = (await fetch(
    "https://bo-api.drivewealth.io/back-office/instruments/AAPL/options",
  {
    method: "GET",
    headers: generalHeaders
  })
 ).json();


const optionsQuote = (await fetch(
    `https://bo-api.drivewealth.io/back-office/quote?symbols=${optionsChain.options[0].symbol}`,
  {
    method: "GET",
    headers: generalHeaders
  })
 ).json();

const optionsOrder = (await fetch(
    "https://bo-api.drivewealth.io/back-office/orders",
  {
    method: "POST",
    headers: generalHeaders,
    body: {
  		accountNo: `${customerAccountNo}`,
   		orderType: "LIMIT",
    	timeInForce: "GTC",
    	expiration:  optionsChain.options[0].symbol,
    	symbol: optionsChain.options[0].symbol,
    	side: "BUY_OPEN",
      quantity: 1,
      price: optionsQuote[0].ask
    }
  })
 ).json();


```

# Assumptions



This recipe assumes options trading is enabled for the customer and has signed the disclosure documents.

For more information on updating the customer for options, see [here](/apis/reference/patch_users-userid).

# Create Session Token

<!-- javascript@1-18 -->

Initiating the process entails generating a session token, which is used in subsequent API requests.

To learn more about tokens, see here.

# Get AAPL Options Chain

<!-- javascript@27-34 -->

An options chain is a comprehensive compilation of all accessible option contracts, encompassing both put and call options, tied to a specific underlying security.

To learn more about an options chain, see [here](/apis/reference/get_instruments-symbolorinstrumentid-options).

# Get AAPL Options Quote

<!-- javascript@36-42 -->

An options quote provides the current value of an option, indicating its worth at a specific moment if you were to exercise it.

To learn more about option quotes, see [here](/apis/reference/get_quotes).

# Place AAPL Options Order

<!-- javascript@44-60 -->

You are now ready to carry out your first options trade.

# Get Order Details



Utilizing a GET request on the orders endpoint and providing the orderID as a parameter will retrieve the order's specifics from the platform.

To learn more about order details, see [here](/apis/reference/get_orders-orderid).