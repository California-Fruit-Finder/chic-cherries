---
title: Testing in sandbox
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
In sandbox, Orders are filled by a simulator, instead of an actual execution venue.

## Filling orders after hours

Orders placed outside of market hours, like equities Orders placed overnight, will be filled at market open, like they would be in production. However, if you would like to test an immediate execution, even outside of market hours, set a special flag on the Account you’re testing in:
[block:code]
{
  "codes": [
    {
      "code": "PATCH /back-office/accounts/{accountID}\n{\n\t\"ignoreMarketHoursForTest\": true\n}",
      "language": "json"
    }
  ]
}
[/block]
This can be particularly helpful for Continuous Integration purposes.

## Magic numbers

To assist in testing specific Order workflows, the following combinations of symbols and quantities can be used to force certain behavior:
[block:parameters]
{
  "data": {
    "h-0": "Symbol",
    "h-1": "Quantity",
    "h-2": "Handling",
    "0-0": "HL",
    "0-1": "176",
    "0-2": "Execute only half of the quantity, and exchange cancel the remainder",
    "1-0": "HL",
    "2-0": "HL",
    "3-0": "HL",
    "4-0": "HL",
    "5-0": "HL",
    "6-0": "HL",
    "7-0": "HL",
    "8-0": "HL",
    "9-0": "HL",
    "10-0": "HL",
    "11-0": "HL",
    "1-1": "177",
    "2-1": "178",
    "3-1": "179",
    "4-1": "1019",
    "5-1": "1039",
    "6-1": "1049",
    "7-1": "1059",
    "8-1": "1069",
    "9-1": "1079",
    "10-1": "1089",
    "11-1": "5089",
    "1-2": "Execute in two fills, at two different prices",
    "2-2": "Execute in 10 share increments, for a total of 18 fills",
    "3-2": "Execute in 20 share increments and send a new fill every 1 second",
    "4-2": "Execute fully, no different from typical execution",
    "5-2": "Execute 1 share at a time",
    "6-2": "Execute 100 shares at a time",
    "7-2": "Returns NOS NAK or failure",
    "8-2": "Execute a partial amount, exchange cancel remainder",
    "9-2": "Execute nothing, exchange cancel everything",
    "10-2": "Execute nothing, leave open and awaiting cancel",
    "11-2": "Execute nothing, leave open and await cancel request"
  },
  "cols": 3,
  "rows": 12
}
[/block]
These quantities can be used for a buy-side order only:
[block:code]
{
  "codes": [
    {
      "code": "POST /back-office/orders\n{\n    \"accountNo\": \"DWCU000440\",\n    \"orderType\": \"MARKET\",\n    \"symbol\": \"HL\",\n    \"side\": \"BUY\",\n    \"quantity\" : 1011\n}",
      "language": "json"
    }
  ]
}
[/block]