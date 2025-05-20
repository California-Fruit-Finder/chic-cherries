---
title: Depositing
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
> 📘
>
> This section of documentation discusses features principally used when DriveWealth’s [Account Management product](doc:choosing-your-integration-model) is enabled. Partners managing customers on their own(under an Omnibus or DVP/RVP setting) won’t have these workflows available.

Depositing customer funds is the act of moving customer funds from its originating source into a DriveWealth brokerage account.

> 🚧 💵 Accepted Currencies
>
> DriveWealth only accepts United States Dollars (USD) for deposits and withdrawals.

## Deposit flow lifecycle

Deposits have a lifecycle in which they can inform a partner about the status of a particular deposit. To understand more about the deposit lifecycle flow see below:

![](https://files.readme.io/1867047-Screen_Shot_2023-01-27_at_3.58.53_PM.png "Screen Shot 2023-01-27 at 3.58.53 PM.png")

## Individual Deposits

Individual deposits refer to funds that will be transferred to DriveWealth for a single customer’s brokerage account. DriveWealth can accept many forms of funds:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Deposit type
      </th>

      <th>
        API method type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        ACH (pull)
      </td>

      <td>
        ACH
      </td>

      <td>
        Automated Clearing House is an electronic funds transfer network that allows an integrator to facilitate the movement of funds.  

        ACH is only available in the United States.
      </td>
    </tr>

    <tr>
      <td>
        ACH (push)
      </td>

      <td>
        None
      </td>

      <td>
        *See above*
      </td>
    </tr>

    <tr>
      <td>
        Wire (push)
      </td>

      <td>
        None
      </td>

      <td>
        Wire, also known internationally as a SWIFT transfer, is an international electronic funds transfer network; allowing the transfer of funds between international banks.  

        SWIFT is available world wide.
      </td>
    </tr>

    <tr>
      <td>
        Paper check (push)
      </td>

      <td>
        None
      </td>

      <td>
        A check is a physical document (normally in paper form) that orders a bank to pay a specific amount of money from a person's account to the person in whose name the check has been issued.  

        International personal checks are not accepted. International draft checks are accepted.
      </td>
    </tr>
  </tbody>
</Table>

### ACH Deposits

DriveWealth provides the ability to use its ACH rails in order to pull customer funds from any U.S. bank account. It is not a requirement to utilize DriveWealth’s ACH rails; a partner can use its own provider to push funds into a customer’s brokerage account. Customers can push money into the brokerage account by utilizing a ACH push as documented under [Pushing funds to Virtual Accounts](https://developer.drivewealth.com/apis/docs/depositing#pushing-funds-to-virtual-accounts).

![](https://files.readme.io/217dde1-Screen_Shot_2023-01-27_at_4.04.24_PM.png "Screen Shot 2023-01-27 at 4.04.24 PM.png")

Pulling funds starts with creating a Linked Bank Account, which stores the details of the customer’s third-party bank account:

```json
POST /back-office/bank-accounts

{
	"bankAccountNumber": "2329...",
	"bankRoutingNumber": "1231...",
	"userID": "abc-def-xyz",
	"bankAccountNickname": "My Checking Account",
	"bankAccountType": "CHECKING"
}

Response:
{
	...
	"id": "bank_d897...",
	...
}
```

The ID of this Linked Bank Account can now be used to create a Deposit, which will automatically be processed:

```json
POST /back-office/funding/deposits

{
  "accountNo": "DWBG000052",
  "amount": 250.50,
  "currency": "USD",
  "bankAccountID": "bank_d897...",
  "type": "ACH"
}
```

## Bulk Deposits

Bulk deposit refers to the process of combining multiple customer deposits into a single transfer to DriveWealth for funding individual brokerage accounts. This approach reduces transfer costs and minimizes the risk of transaction failures.

> 📘 Is bulk right for your company?
>
> Bulk deposits are a good fit if your company or a third-party provider (e.g., a banking-as-a-service platform) can aggregate multiple customer deposits into a single account for transfer to DriveWealth. If you or your provider can custody and transfer customer funds, bulk funding is likely the right solution.

The bulk deposit flow starts by indicating how much money will be transferred for each individual customer account

```json
POST /back-office/funding/deposits

{
  "accountNo": "DWBG000052",
  "amount": 100.00,
  "currency": "USD",
  "type": "BULK_FUNDING",
  "bankAccountID": "bank_a4656e60-321e-425b-aa0d-a2e75c38885f",
  "settlementProfileID": "settlement-profile-1"  //optional
}
```

This API can be utilized throughout the day to support additional customer deposit requests.

> ❗️ Travel Rule Requirement
>
> For accounts trading in a Bulk capacity, DriveWealth requires the Travel rule details sent for every deposit request made.\
> To learn more about this see: [Travel Rule](https://developer.drivewealth.com/apis/docs/travel-rule)

Although customers may not have settled money in their brokerage Account, DriveWealth can still allow them to trade on funds in transit. This is often referred to as Instant Trading.

> 🚧 Instant trading requires Margin Accounts with 1:1 leverage
>
> Instant Trading can only be used with Margin Accounts with 1:1 leverage (see [Enabling leverage](doc:enabling-leverage)). Why? Cash accounts are subject to [Good Faith Violations](doc:trading-violations). If a Cash account buys assets with funds that are in transit, then sells those assets before the funds arrive, they are subject to GFVs and can be subject to restriction or even closure.

With Instant Trading, after using the Create Deposit API, certain cash values in the account will update while others remain unchanged. For instance, if an account starts with a $0 balance and you create a $200 BULK\_FUNDING deposit, the [Retrieve Money Details by Account API](https://developer.drivewealth.com/apis/reference/get_accounts-accountid-summary-money) will reflect the following changes:

```json
GET /back-office/accounts/{accountID}/summary/money
{
  "accountID": "cc07f91b-7ee1...",
  "accountNo": "DWBG000052",
  "tradingType": "MARGIN",
  "updated": "2022-12-25T18:41:32.440Z",
  "cash": {
    "cashAvailableForTrade": 200.0,
    "cashAvailableForWithdrawal": 0,
    "cashBalance": 0,
    "noBuyingPowerReason": [],
    "cashSettlement": [],
    "pendingPaymentsAmount": 200.0
  },
  "payments": {
    "buyingPower": {
      "pendingDepositsAmountAvailable": 200.0,
      "pendingDepositsAmountNotAvailable": 0
    },
    "redemptions": {
      "amountWithheldFromRedemptions": 0
    }
  }
}
```

As shown, the funds are immediately available for trading but not yet available for withdrawal. The withdrawable balance will increase once the funds are physically received by DriveWealth. 

The partner is responsible for settling the aggregated amounts with DriveWealth on a T+1 basis.\
To learn more about the settlement process, see: [One Settlement](https://developer.drivewealth.com/apis/docs/all-settlements#one-settlement).

## Pushing funds to Virtual Accounts

When pushing funds to DriveWealth, a Virtual Account provides a unique banking and routing number to direct funds into, to assist in the efficient processing and tracking of funds. 

For individual deposits, each Account that is created has a unique Virtual Account automatically setup, which can be retrieved via the [Retrieve Virtual Bank Account by Account](ref:get_accounts-accountid-funding-deposit-instructions) API. Customers can send funds via ACH or a Wire directly from your Banking application into the Virtual account details provided to them.

```json
GET /back-office/accounts/{accountID}/funding/deposit-instructions

{
  ...
  "wireDetails": {
    "bankAccountNumber": "495...",
    "bankName": "JPMorgan Chase Bank National Association",
    "bankSwiftCode": "CHASUS33",
    ...
  },
  "achDetails": { ... },
  "wireDomesticDetails": { ... },
  ...
}
```

## Seasoning periods

The seasoning period is the time in days that must elapse before a Withdrawal can be made from deposited funds. The seasoning period includes deposited funds that were not invested and any purchases of securities that may have been sold and settled to the account.

| Deposit Type | Default Seasoning Period |
| :----------- | :----------------------- |
| ACH          | 30 days                  |
| WIRE         | Instant                  |
| CHECK        | 14 days                  |

These are the default seasoning periods which can be adjusted during your integration.

## Cash Rewards

Rewards are a great way to invite and incentivize customers to partners app. DriveWealth enable partners to be able to deposit money directly to customer accounts via their Cash Promotion Account. This Cash Promotion Account is fully funded by the partner and is owned/managed by the partner.

For more details on buying power; see above for more details.

```json
POST /back-office/funding/deposits

{
  "accountNo": "DWBG000052",
  "amount": 5.00,
  "currency": "USD",
  "type": "CASH_PROMOTION" 
}
```
