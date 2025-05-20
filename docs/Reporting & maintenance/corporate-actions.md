---
title: Corporate actions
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
Corporate actions affect all customers who hold security positions, and encompass a wide variety of different situations. For example, an issuer may decide to pay a dividend to all shareholders, where each receives a cash amount for every share owned. Or, one company could get purchased by another, and existing shareholders exchange their shares for stock in the acquirer. Situations like these occur frequently, and your product will need to display these changes appropriately for customers to understand what's happening to their account.
[block:api-header]
{
  "title": "Mandatory actions"
}
[/block]
Brokerage firms like DriveWealth that handle customer-facing account adjustments receive corporate action details reported to the DTCC, the central custodian in the United States. Corporate actions are one of the most operationally intensive processes firms are required to fulfill. Many of these actions are mandatory, meaning they are automatically applied to customer accounts.

Imagine that ABCD is being acquired by WXYZ, in an all-stock deal. Existing ABCD shareholders will automatically see their ABCD position removed, and a new WXYZ position added. Often this is not one-for-one (meaning the position quantities will differ), or there may also be cash credited. Ensure that you are displaying the full details of this transaction in the customer's activity view, and consider having support staff prepared to answer questions regarding this event.
[block:api-header]
{
  "title": "Voluntary actions"
}
[/block]
Some corporate actions are optional, and not applied to an account automatically. The most common example of this is a proxy vote opportunity, when shareholders can cast votes for an upcoming shareholder meeting. Customers can choose to take advantage of this opportunity, or do nothing, and there will be no impact on their account.

Sometimes, a corporate action occurs which is voluntary for the shareholder, but if opted-in, triggers a mandatory change. For example, a tender offer could be announced to tender ABCD stock at $10 per share. If a shareholder opts-in, their position will be frozen until pay date and automatically swapped for cash. You can learn more about [tender offers](doc:tender-offers) and other voluntary action types from the sidebar.
[block:api-header]
{
  "title": "Corporate action timeline"
}
[/block]
In general, a corporate action has several important dates:
[block:parameters]
{
  "data": {
    "h-0": "Date",
    "h-1": "Description",
    "0-0": "Announcement date",
    "1-0": "Record date",
    "2-0": "Ex date",
    "3-0": "Pay date",
    "0-1": "The day an upcoming action is made publicly known",
    "1-1": "The last day by which a customer must own a security to benefit from the corporate action",
    "2-1": "The first day the security will trade with its price will be adjusted by the corporate action",
    "3-1": "The expected day that shareholders (as of the record date) will be paid cash or stock, or have their position adjusted",
    "4-0": "Post date",
    "4-1": "The day that DriveWealth posts the corporate action event. This date may differ from pay date."
  },
  "cols": 2,
  "rows": 5
}
[/block]
Both the Transactions API and Events system will reflect corporate action updates overnight after the pay date.
[block:api-header]
{
  "title": "Corporate action notifications"
}
[/block]
You will receive real-time notifications of corporate actions via the [Events API](ref:stock-splits), and in turn be able to send real-time notifications to customers and better understand/anticipate corresponding updates to positions and/or cash entries to underlying customer accounts that will be processed by DriveWealth.
[block:api-header]
{
  "title": "Displaying action details"
}
[/block]
When requesting current account information via the [Transactions API](ref:get_accounts-accountid-summary-transactions) or [Account Summary API](ref:get_accounts-accountid-summary), positions and cash will automatically be updated for any corporate actions that take place.

DriveWealth will send emails to shareholders of record when a voluntary corporate action occurs. Read [Shareholder communications](doc:shareholder-communications)  to learn more about these communications.
[block:api-header]
{
  "title": "Adjustments to orders"
}
[/block]
Orders that are pending for a security can be modified unless a corporate action takes place and it falls under on the dates outlined below. 
[block:parameters]
{
  "data": {
    "h-0": "Corporate Action Type",
    "h-1": "Date",
    "0-0": "Dividends",
    "0-1": "EX date",
    "1-0": "All other events",
    "1-1": "Post date"
  },
  "cols": 2,
  "rows": 2
}
[/block]