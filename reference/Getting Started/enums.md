---
title: Enumerations
excerpt: Everything enum related.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
DriveWealth uses enums in different places to represent specific meanings. Below is a list of\
available enums.

> 👀 Enum, not here?
>
> Our apologies, drop us an email at [devex@drivewealth.com](mailto:devex@drivewealth.com) or on the right hand side click on ✏️\
> Suggest Edits with the specifics of what is missing.

# Users

#### User Status

| ENUM     | Definition                  |
| :------- | :-------------------------- |
| PENDING  | A user is pending approval. |
| APPROVED | A user has been approved.   |
| REVOKED  | A user has been rejected.   |
| CLOSED   | A user has been closed.     |

#### Identification Types

| ENUM    | Definition                                |
| :------ | :---------------------------------------- |
| SSN     | Social Security Number                    |
| US\_TIN | Tax ID Number                             |
| FTIN    | Foreign Tax ID Number                     |
| EIN     | Employer Identification Number            |
| GIIN    | Global Intermediary Identification Number |
| FTNLO   | Foreign TIN Not Legally Required          |

# Accounts

#### Account Management Types

| ENUM               | Definition                                                                                                                                           |
| :----------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| SELF               | A user directs **without** any advice trades their own account.                                                                                      |
| ADVISORY           | A user's account is accessible to an Investment Advisor or Investment Advisor Representative, but trades are place only by the user's authorization. |
| RIA\_MANAGED       | An Investment Advisor has discretion to exercise trades in the user's account.                                                                       |
| CUSTODIAL          | An account for the benefit of a minor.                                                                                                               |
| CUSTODIAL\_MANAGED | An account for the benefit of a minor that is managed by an Investment Advisor.                                                                      |
| RESERVED           | A cash management account, only for deposit and not for purchasing securities.                                                                       |

#### Account Status

| ENUM                  | NUM | Definition                                                            |
| :-------------------- | :-- | :-------------------------------------------------------------------- |
| PENDING               | 1   | The account is in a pending state, most likely due to KYC.            |
| OPEN                  | 2   | The account is open and trades allowed to be placed into the account. |
| OPEN\_NO\_NEW\_TRADES | 3   | The account is open and no new trades can be placed.                  |
| FROZEN                | 4   | The account is frozen and no new trades can be placed.                |
| CLOSED                | 9   | The account is closed.                                                |

#### Account Type

| ENUM               | Definition                                                                                                                                                                   |
| :----------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SELF               | A self directed account where the customer only has the ability to execute trades into this account.                                                                         |
| ADVISORY           | An account where the customer is advised on their particular account, the customer only has the ability to execute trades into this account.                                 |
| MANAGED            | An account that is managed by registered investment advisor (RIA).                                                                                                           |
| RIA\_MANAGED       | An account that is managed by registered investment advisor (RIA) via Autopilot.                                                                                             |
| CUSTODIAL          | An account that is managed by an parent/gurdian that the beneficiary is a child. Commonly known as UTMA/UGMA accounts.                                                       |
| CUSTODIAL\_MANAGED | An account that is managed by registered investment advisor (RIA).                                                                                                           |
| HSA\_SELF          | An account that is for HSA funds to be invested, where the customer only has the ability to execute trades into this account.                                                |
| HSA\_ADVISORY      | An account where HSA funds to be invested, where the customer is advised on their particular account, the customer only has the ability to execute trades into this account. |
| HSA\_RIA\_MANAGED  | An account where HSA funds to be invested, where the account is managed by registered investment advisor (RIA) via Autopilot.                                                |

#### Account Status Change Reason

| ENUM                   | Code | Definition                               |
| ---------------------- | ---- | ---------------------------------------- |
| OTHER                  | 0    | Other                                    |
| ACAT                   | 1    | ACATS is processing                      |
| ACCOUNT\_TRANSFERRED   | 2    | Account has been transferred             |
| COMPLIANCE\_RESTRICTED | 3    | Partner has restricted the account       |
| DECEASED               | 4    | The person is deceased                   |
| DUPLICATE\_ACCOUNT     | 5    | Duplicate Account                        |
| FINRA\_RESTRICTIONS    | 6    | FINRA restriction applied on the account |
| LEGAL\_AML             | 7    | Legal Restriction (Fraud/AML)            |
| MARGIN\_CALLS          | 8    | Margin call occurred on the account      |
| PARTNER\_RESTRICTED    | 9    | Partner has restricted the account       |
| PAYMENT\_FAILURE       | 10   | Payment failed on the account            |
| PDT\_RESTRICTIONS      | 11   | PDT restriction applied on the account   |

# Deposits

#### Deposit Status

| ENUM       | NUM    | Definition                                                          |
| :--------- | :----- | :------------------------------------------------------------------ |
| STARTED    | **0**  | A new deposit request was received.                                 |
| PENDING    | **1**  | The deposit details was accepted.                                   |
| SUCCESSFUL | **2**  | The deposit was successful.                                         |
| FAILED     | **3**  | The deposit was not successful, thus failed.                        |
| OTHER      | **4**  | The deposit is in a suspended state.                                |
| RETURNED   | **5**  | The deposit was returned to the originating bank.                   |
| APPROVED   | **14** | The deposit was approved.                                           |
| REJECTED   | **15** | The deposit was rejected.                                           |
| ON\_HOLD   | **16** | The deposit details was accepted, but is not ready to be processed. |
| -          | **-1** | An error occurred during the deposit.                               |

# Withdrawals

#### Withdrawals Status

| ENUM          | VAR    | Definition                                                                                                                              |
| :------------ | :----- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| STARTED       | **0**  | A new withdrawal was received.                                                                                                          |
| PENDING       | **1**  | The withdrawal details was accepted.                                                                                                    |
| SUCCESSFUL    | **2**  | The withdrawal was successful.                                                                                                          |
| FAILED        | **3**  | The withdrawal was not successful, thus failed.                                                                                         |
| OTHER         | **4**  | The withdrawal is in a suspended state.                                                                                                 |
| RIA\_PENDING  | **11** | The withdrawal is being handled by the RIA (AutoPilot) and the withdrawal details was accepted.                                         |
| RIA\_APPROVED | **12** | The withdrawal is approved when cash has settled against the managed account via AutoPilot.                                             |
| RIA\_REJECTED | **13** | The withdrawal is rejected when there is not enough has in the account after the selling of securities to cover the withdrawal request. |
| APPROVED      | **14** | The withdrawal was approved.                                                                                                            |
| REJECTED      | **15** | The withdrawal was rejected.                                                                                                            |
| ON\_HOLD      | **16** | The withdrawal details was accepted, but is not ready to be processed.                                                                  |
| -             | **-1** | An error occurred during the withdrawal.                                                                                                |

# Orders

#### Order Status

| ENUM            | NUM   | Definition                                    |
| :-------------- | :---- | :-------------------------------------------- |
| NEW             | **0** | A newly created order received by the system. |
| PARTIAL\_FILL   | **1** | An order was partially filled.                |
| FILL            | **2** | An order was fully filled.                    |
| CANCELED        | **4** | An order was canceled.                        |
| PENDING\_CANCEL | **6** | An order was submitted to be canceled.        |
| REJECTED        | **8** | An order was rejected.                        |
| SUSPENDED       | **9** |                                               |
| PENDING\_NEW    | **A** |                                               |
| CALCULATED      | **B** |                                               |
| EXPIRED         | **C** |                                               |

#### Order Type

| ENUM                | VAR   | Definition                 |
| :------------------ | :---- | :------------------------- |
| MARKET              | **1** | A market order.            |
| LIMIT               | **2** | A limit order.             |
| STOP                | **3** | A stop order.              |
| STOP\_LIMIT         | **4** | A stop limit order.        |
| MARKET\_IF\_TOUCHED | **6** | A market if touched order. |
| UNKNOWN             | **m** | An unknown order.          |

#### TimeInForce type

| ENUM | VAR   | Definition                       |
| :--- | :---- | :------------------------------- |
| DAY  | **0** | Order expires at next close.     |
| GTC  | **1** | Order expires at specified date. |
| MOO  | **2** | Market On Open.                  |
| GTX  | **5** | Order placed in extended hours.  |
| MOC  | **7** | Market On Close.                 |
| IOC  | **3** | Immediate Or Cancel.             |
| FOK  | **4** | Fill Or Kill.                    |

#### Exercise Status

| ENUM      | Definition                                                   |
| :-------- | :----------------------------------------------------------- |
| SUBMITTED | Exercise Request submitted by Ops.                           |
| REJECTED  | Exercise Request Rejected for some reason by Ops.            |
| ACCEPTED  | Exercise Request Accepted. Need to lock up position / cash.  |
| COMPLETED | Exercise Request Completed and  entered into ABN - terminal. |
| ERROR     | Error while submit Exercise Request.                         |

#### Exercise Type

| ENUM      | Definition             |
| :-------- | :--------------------- |
| EARLY     | Early Exercise.        |
| EXCEPTION | Exercise by Exception. |
| DNE       | Do Not Exercise.       |

# Instruments

#### Instrument Type

| ENUM               | Code   | Definition                                                                                        |
| :----------------- | :----- | :------------------------------------------------------------------------------------------------ |
| EQUITY\_INDICES    | **1**  | Represents indices that track the performance of equity markets.                                  |
| METALS             | **2**  | Represents commodities like gold, silver, and other precious metals.                              |
| ENERGY             | **3**  | Represents energy-related commodities like oil and natural gas.                                   |
| INTEREST\_RATES    | **4**  | Represents instruments tied to interest rate movements.                                           |
| FX                 | **5**  | Represents foreign exchange or currency trading.                                                  |
| EQUITIES           | **6**  | Represents individual stocks or shares of companies.                                              |
| ETFS               | **7**  | Represents Exchange-Traded Funds, which are investment funds traded on stock exchanges.           |
| MUTUAL\_FUNDS      | **8**  | Represents pooled investment funds managed by professionals.                                      |
| CYBER\_SECURITY    | **9**  | Represents securities related to cybersecurity companies or technologies.                         |
| ETN                | **10** | Represents Exchange-Traded Notes, which are debt securities.                                      |
| ADR                | **11** | Represents American Depositary Receipts, which are stocks of foreign companies traded in the U.S. |
| ALTERNATIVE\_ASSET | **12** | Represents non-traditional assets like private equity or hedge funds.                             |
| IPO                | **13** | Represents Initial Public Offerings, where companies go public.                                   |
| CRYPTO             | **14** | Represents cryptocurrencies like Bitcoin, Ethereum, etc.                                          |
| OPTIONS            | **15** | Represents financial derivatives that give the right to buy or sell an asset.                     |
| DEBT               | **16** | Represents fixed-income securities like bonds or loans.                                           |

#### Instrument Status

| ENUM        | Definition |
| :---------- | :--------- |
| INACTIVE    | Inactive   |
| ACTIVE      | Active     |
| CLOSE\_ONLY | Closed     |
| EXPIRED     | Expired    |

# Asset Transfers

#### Asset Transfer Status

| ENUM       | Definition                                              |
| :--------- | :------------------------------------------------------ |
| STARTED    | Asset transfer request has been initiated.              |
| PENDING    | Asset transfer request is pending.                      |
| SUCCESSFUL | Asset transfer request has been successfully completed. |
| ON\_HOLD   | Asset transfer request is on hold.                      |
| FAILED     | Asset transfer is failed.                               |

### ACAT

#### ACAT Source Account Type

| ENUM         | Definition                    |
| :----------- | :---------------------------- |
| INDIVIDUAL   | Individual Account            |
| JOINT        | Joint Account                 |
| CORPORATE    | Corporate or Trust Account    |
| CUSTODIAL    | Custodial/Minor/Teen Account  |
| IRA          | Individual Retirement Account |
| RIA\_MANAGED | Robo Advisor Managed Account  |

#### ACAT Transfer type

| ENUM    | Definition             |
| :------ | :--------------------- |
| FULL    | Full Acats Transfer    |
| PARTIAL | Partial Acats Transfer |

#### ACAT Transit Type

| ENUM      | Definition             |
| :-------- | :--------------------- |
| ACAT\_IN  | Incoming ACAT Transfer |
| ACAT\_OUT | Outgoing ACAT Transfer |

#### ACAT Settlement Codes

| ENUM                           | Code |
| :----------------------------- | :--- |
| ACAT\_RECEIVED                 | 000  |
| ACAT\_READY                    | 1ED  |
| ACAT\_READY\_AFTER\_CUTOFF     | 1EL  |
| ACAT\_SENT                     | TXX  |
| ACAT\_SENT                     | TIF  |
| ACAT\_SENT                     | TIL  |
| ACAT\_ACK                      | 100  |
| ACAT\_ADJUST                   | 110  |
| ACAT\_ADJUST                   | 120  |
| ACAT\_IN\_PROGRESS             | 130  |
| ACAT\_UNDER\_REVIEW            | 200  |
| ACAT\_REVIEW\_ACK              | 2ED  |
| ACAT\_REVIEW\_ACK              | 2EL  |
| ACAT\_REVIEW\_SENT             | 2XX  |
| ACAT\_REVIEW\_ADJUST           | 210  |
| ACAT\_REVIEW\_ERROR            | 220  |
| ACAT\_REVIEW\_ACK              | 22D  |
| ACAT\_REVIEW\_ACK              | 22L  |
| ACAT\_REVIEW\_ACK              | 22X  |
| ACAT\_REVIEW\_ACCEPTED         | 230  |
| ACAT\_PTR\_IN\_PROGRESS        | 500  |
| ACAT\_SETTLEMENT\_IN\_PROGRESS | 300  |
| ACAT\_SETTLED                  | 310  |
| ACAT\_REJECTED                 | 140  |
| ACAT\_PURGE                    | 400  |
| ACAT\_REJECTED                 | 600  |
| ACAT\_PTR\_REJECTED            | 510  |

#### ACAT Rejection Codes

| ENUM                   | Code        | Description                                   |
| :--------------------- | :---------- | :-------------------------------------------- |
| UNKNOWN                | **Unknown** | Unknown                                       |
| SSN\_NOT\_MATCH        | **01**      | SSN/Tax ID Mismatch                           |
| ACCOUNT\_NOT\_MATCH    | **02**      | Account Title Mismatch                        |
| DOC\_REQUIRED          | **03**      | Documentation Needed                          |
| ACCOUNT\_FLAT          | **04**      | Account Flat                                  |
| BROKER\_NOT\_MATCH     | **05**      | Invalid Broker Account Number                 |
| DUPLICATE\_REQUEST     | **06**      | Duplicate                                     |
| ACCOUNT\_IN\_TRANSIT   | **07**      | Account in Distribution or Transfer           |
| BROKER\_REJECTED       | **08**      | Client Rescinded                              |
| MISSING\_AUTH\_SIGN    | **09**      | Missing Authorized Signature                  |
| MISSING\_FUND          | **21**      | Insufficient portfolio value to support debit |
| SYMBOL\_NOT\_SUPPORTED | **22**      | Instrument not supported                      |
| QUANTITY\_MISMATCH     | **23**      | Instrument quantity mismatch                  |
