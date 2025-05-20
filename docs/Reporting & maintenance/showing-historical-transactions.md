---
title: Showing historical transactions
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
All activity that occurs in an Account—whether deposits, withdrawals, trades, corporate actions, or others—are journaled via Transaction objects. These can be listed for any date range to show the historical activity in an Account.

For example, a purchase of an equity would result in the following Transaction:
[block:code]
{
  "codes": [
    {
      "code": "{\n      \"orderId\": \"IC.4c108af2-3c65-4215-84f6-b9b338528096\",\n      \"orderNo\": \"ICPB023294\",\n      \"symbol\": \"AAPL\",\n      \"cumQty\": 1,\n      \"orderStatus\": \"2\",\n      \"orderType\": \"1\",\n      \"orderQty\": 1,\n      \"limitPrice\": 0,\n      \"stopPrice\": 0,\n      \"executedPrice\": 122.47,\n      \"side\": \"B\",\n      \"createdWhen\": \"2021-03-22T15:23:21.100Z\",\n      \"updatedWhen\": \"2021-03-22T15:23:21.102Z\",\n      \"updatedReason\": \"market_order-buy-filled\",\n      \"commission\": 0,\n      \"commissionDesc\": \"Standard Commission\",\n      \"isoTimeRestingOrderExpires\": \"2021-03-22T20:00:00.000Z\",\n      \"executedWhen\": \"2021-03-22T15:23:21.102Z\",\n      \"realizedPL\": null,\n      \"orderCashAmt\": 0\n}",
      "language": "javascript"
    }
  ]
}
[/block]
View the [List Transactions by Account](ref:get_accounts-accountid-transactions) API to learn more about each field returned.

Generally, each Transaction manipulates cash, a single asset position, or both. Some actions, which result in multiple positions being adjusted, can result in multiple Transactions being created. You can see examples of these in [Creating an order](doc:creating-an-order) and in the API Reference for [Corporate action Events](ref:stock-splits).
[block:api-header]
{
  "title": "List of Transaction types"
}
[/block]
Each Transaction has a `finTranTypeID` which informs the overall type of journal that took place.

| Transaction type | Description |
| - | - |
| CSR | A deposit |
| CSD | A withdrawal |
| FEE | A fee was deducted from the account. Fee types can include AUM and withdrawal fees |
| JNLC | A cash journal was made from one account to another |
| CADJ | "A credit adjustment was made |  generally used for returned ACH transactions" |
| INT | An interest adjustment |
| SPUR | A security (stock/ETF/ADR) was bought |
| SSAL | A security (stock/ETF/ADR) was sold |
| MERGER_ACQUISITION | A merger or acquisition has taken place |
| DIV | A dividend payment |
| DIVTAX | A tax withholding on a dividend |
| DIVNRA | A tax withholding on a dividend for a non-resident alien |
| STCK | A stock price adjustment |
| COMM | A commission |
| SPINOFF | Stock spinoff |
| STOCK_SPLIT | Stock split/reverse stock split |
| ACATS_CASH | ACATS cash delivery or receive |
| ACATS_STOCK | ACATS stock delivery or receive |
| CCPUR | Crypto Currency Purchase |
| CCSAL | Crypto Currency Sale |
| SLIP | An interest payment for security lending rebates |
| DIVM | A dividend that is received when shares are on loan as part of the fully paid security lending program |