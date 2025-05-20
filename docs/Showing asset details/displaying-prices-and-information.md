---
title: Displaying prices and information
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
[block:api-header]
{
  "title": "Asset details"
}
[/block]
Every asset on the DriveWealth platform has associated fundamental and general information data. These data points can allow investors to make more informed decisions, or help platforms ingest typical asset components such as a company logo. 
[block:callout]
{
  "type": "warning",
  "body": "Most fundamental data is updated on a daily basis and should be stored in cache to limit the total number of requests to the instrument's endpoint. General information such as logo and prospectus links that do not update frequently can be stored for longer.",
  "title": "Data updates"
}
[/block]
Data is retrieved through the instruments endpoint, requiring an already stored `instrumentID`. Please note `instrumentID`’s are different between DriveWealth environments. 

Upon a successful request, the API returns point in time quote information for the requested symbol. A Partner should expect the following data within a successful response:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"symbol\": \"AAPL\",\n  \"reutersPrimaryRic\": \"AAPL.O\",\n  \"name\": \"Apple, Inc.\",\n  \"description\": \"Apple Inc. designs, manufactures and markets mobile communication and media devices, personal computers and portable digital music players. The Company sells a range of related software, services, accessories, networking solutions, and third-party digital content and applications. The Company's segments include the Americas, Europe, Greater China, Japan and Rest of Asia Pacific. The Americas segment includes both North and South America. The Europe segment includes European countries, India, the Middle East and Africa. The Greater China segment includes China, Hong Kong and Taiwan. The Rest of Asia Pacific segment includes Australia and the Asian countries not included in the Company's other operating segments. Its products and services include iPhone, iPad, Mac, iPod, Apple Watch, Apple TV, a portfolio of consumer and professional software applications, iPhone OS (iOS), OS X and watchOS operating systems, iCloud, Apple Pay and a range of accessory, service and support offerings.\",\n  \"sector\": \"Technology\",\n  \"longOnly\": true,\n  \"orderSizeMax\": 10000,\n  \"orderSizeMin\": 1e-8,\n  \"orderSizeStep\": 1e-8,\n  \"exchangeNickelSpread\": false,\n  \"close\": 0,\n  \"fundamentalDataModel\": {\n    \"instrumentID\": \"a67422af-8504-43df-9e63-7361eb0bd99e\",\n    \"symbol\": \"AAPL\",\n    \"companyName\": \"APPLE INC\",\n    \"openPrice\": 207.86,\n    \"bidPrice\": 204.74,\n    \"askPrice\": 204.75,\n    \"lowPrice\": 203.53,\n    \"highPrice\": 208.55,\n    \"fiftyTwoWeekLowPrice\": 142,\n    \"fiftyTwoWeekHighPrice\": 233.47,\n    \"cumulativeVolume\": 16934795,\n    \"marketCap\": 915766600000,\n    \"peRatio\": 17.9371,\n    \"dividendYield\": 1.4916,\n    \"earningsPerShare\": 11.5119,\n    \"dividend\": 3.08,\n    \"sharesOutstanding\": 4515829802,\n    \"timeLastUpdate\": \"19:37:00\",\n    \"bookValuePerShare\": \"22.53361\",\n    \"cashFlowPerShare\": \"14.38949\",\n    \"operatingIncome\": \"72903000000\",\n    \"pbRatio\": \"9.51980\",\n    \"volumeMovingAverage10Day\": 30891720,\n    \"volumeMovingAverage25Day\": 31570250,\n    \"volumeMovingAverage50Day\": 26449505,\n    \"priceMovingAverage50Day\": 203.529,\n    \"priceMovingAverage150Day\": 191.2912,\n    \"priceMovingAverage200Day\": 185.6304,\n    \"roe\": \"0.5062\"\n  },\n  \"id\": \"a67422af-8504-43df-9e63-7361eb0bd99e\",\n  \"type\": \"EQUITY\",\n  \"exchange\": \"NSQ\",\n  \"url\": \"http://investor.apple.com\",\n  \"status\": \"ACTIVE\",\n  \"exchangeThresholdOverride\": null,\n  \"houseThresholdOverride\": null,\n  \"closePrior\": 206.49,\n  \"image\": \"http://syscdn.drivewealth.net/images/symbols/aapl.png\"\n}\n",
      "language": "javascript"
    }
  ]
}
[/block]
For assets such as mutual funds and ETFs certain data may be unavailable as they do not relate to funds. This could include `earningsPerShare` and `peRatio`. 
[block:callout]
{
  "type": "info",
  "body": "Every logo allows for customization through hosting on [imgix](https://imgix.com). For example, to render a logo and adjust its size, it’s possible to add `/fit=crop&w=300&max-h=300` to the image URL.",
  "title": "Logo query parameters"
}
[/block]

[block:api-header]
{
  "title": "Quotes and prices"
}
[/block]
DriveWealth offers three different options for retrieving the prices of assets: 
[block:parameters]
{
  "data": {
    "h-0": "Market data option",
    "h-1": "Coverage",
    "h-2": "Price",
    "h-3": "Typical use",
    "0-0": "Referential Feed",
    "1-0": "Consolidated Exchange Feed",
    "2-0": "15 Minute Delayed Feed",
    "0-1": "Equities (listed, core session, includes OTC), Crypto",
    "1-1": "Equities (listed, core+extended sessions)",
    "2-1": "Equities (listed, core session)",
    "0-2": "Per customer, per month",
    "1-2": "Per request",
    "2-2": "Free",
    "0-3": "Display data prior to and on execution for non-US Partners / Customers",
    "1-3": "Display data prior to a customer submitting a trade, and prior to its execution",
    "2-3": "Watchlist and symbol searches"
  },
  "cols": 4,
  "rows": 3
}
[/block]
A user must first be successfully created in order for a customer to be shown the market data. This is required because DriveWealth has a reporting requirement to the exchanges for who is accessing the data.

All market data endpoints require that the `userID` of the customer who is being provided the quote is passed as a parameter within the header of the API call being made; as shown below.

[block:code]
{
  "codes": [
    {
      "code": "GET /back-office/quotes/AAPL\ndw-customer-user-id: {userID}",
      "language": "javascript"
    }
  ]
}
[/block]
Upon a successful request, the API returns point in time quote information for the requested symbol.
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"symbol\": \"AAPL\",\n    \"bid\": 208.94,\n    \"ask\": 208.96,\n    \"lastTrade\": 208.95,\n    \"change\": 3.24,\n    \"open\": 208.39,\n    \"high\": 208.95,\n    \"low\": 207.32,\n    \"close\": 0,\n    \"priorClose\": 205.7,\n    \"volume\": 9663099,\n    \"marketCondition\": \"NORMAL\",\n    \"dataProvider\": \"BATS\"\n}",
      "language": "javascript"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "warning",
  "body": "DriveWealth does not allow redistribution or non display of market data, meaning: partners may not store any data received for further use within their infrastructure.",
  "title": "Storing data"
}
[/block]
You’ll notice above that there are multiple numbers that can be used to represent the single “price” of a security. For most assets, these 3 values are important in different contexts:
  * `bid` — Shown at the time when a sale is being contemplated by customer
  * `ask` — Shown at the time when a buy is being contemplated by the customer
  * `lastTrade` — Displayed as a primary price of the asset elsewhere in the experience

US-regulated firms are required to show additional data points at certain points of the investing experience based on local regulations. Notice that when requesting a quote from the Consolidated Data Feed, additional values like the reporting exchanges and bid/ask volume are returned:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"symbol\": \"AAPL\",\n    \"bid\": 170.6,\n    \"ask\": 170.62,\n    \"open\": 170.4,\n    \"high\": 170.95,\n    \"low\": 169.16,\n    \"timeOffset\": 1544627364231,\n    \"volume\": 6259019,\n    \"askSize\": 4,\n    \"bidSize\": 3,\n    \"change\": 1.99,\n    \"lastTradeExchange\": \"DA\",\n    \"bestBidExchange\": \"Q\",\n    \"bestAskExchange\": \"BT\",\n    \"lastTrade\": 170.62,\n    \"lastTradeSize\": 100,\n    \"marketCondition\": \"NORMAL\",\n    \"tradeCount\": 39169,\n    \"close\": 0,\n    \"priorClose\": 168.63\n}",
      "language": "javascript"
    }
  ]
}
[/block]