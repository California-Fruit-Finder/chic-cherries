---
title: Fractionalized assets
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
All asset types on DriveWealth’s platform can support fractional purchases, sales, and holdings.

[block:api-header]
{
  "title": "Determining fractional support"
}
[/block]
To verify that an asset is supported fractionally, refer to its Instrument details:

[block:code]
{
  "codes": [
    {
      "code": "GET /back-office/instruments/AAPL\n{\n  \"symbol\": \"AAPL\",\n  \"name\": \"Apple, Inc.\",\n  \"sector\": \"Technology\",\n  \"longOnly\": true,\n  \"orderSizeMax\": 10000,\n  \"orderSizeMin\": 0.00000001,\n  \"orderSizeStep\": 0.00000001,\n  \"id\": \"a67422af-8504-43df-9e63-7361eb0bd99e\",\n  \"type\": \"EQUITY\",\n  ...\n}",
      "language": "javascript"
    }
  ]
}
[/block]
This equity asset can be traded in increments of 0.00000001 share. This is common across nearly all equities on the platform, though in very rare circumstances, an equity asset may need to be disabled for fractional trading by updating these values.

Note that some assets, like mutual funds, have a minimum purchase amount. These can still be traded fractionally, but the Order will need to meet the minimum requirement.

[block:api-header]
{
  "title": "Trading fractionally"
}
[/block]
Order creation allows for two fields to specify an amount:
  * **quantity** — An exact number of units to buy or sell
  * **amountCash** — An exact amount of USD to buy or sell 

Choose one based on the intended experience. For example:

> The last price of ABCD was $40/share. Andre places an order to purchase 3 shares. The Order is completed, and Andre receives exactly 3 shares, but pays $122.94, since the price of ABCD changed while the Order was being submitted.

> The last price of WXYZ was $20/share. Joseph places an order to purchase $1,000 worth of stock. The Order is completed, and Joseph receives exactly $1,000 worth of shares, which is equal to 50.0531 shares by the time the Order is completed.

When a customer is selling stock, be cautious of submitting cash-denominated trades that are very close to their total position. For example:

> The last price of EFGH was $10/share. Isaiah holds 5 shares, worth $50, and submits an order to sell $50 worth of stock. When the order is completed, Isaiah receives $50 in cash, but still has $0.01 worth of stock left in his account, because the price changed while the order was being placed.

To avoid this edge case, it is common for an implementation to switch an Order’s definition to being denominated in a quantity before being sent to DriveWealth, if the customer is clearly intending to sell their entire position.