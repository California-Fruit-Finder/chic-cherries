---
title: Using Plaid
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
DriveWealth and Plaid have partnered to allow for a quick and seamless integration between Plaid bank accounts and DriveWealth's money movement APIs. Partners utilizing DriveWealth's ACH pull functionality to fund brokerage accounts can utilize banking tokens already configured at Plaid.

## Getting started
[block:callout]
{
  "type": "info",
  "title": "Get Plaid API keys",
  "body": "To utilize this integration, you'll need to have a Plaid sandbox account already configured.\n\n[Sign up on Plaid.com](https://dashboard.plaid.com/signup/drivewealth)"
}
[/block]
Existing Plaid customers can immediately utilize the combined integration, just by enabling it in the Integrations section of the Plaid dashboard:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f55cc28-plaid.png",
        "plaid.png",
        1990,
        728,
        "#000000"
      ]
    }
  ]
}
[/block]
## Obtaining processor tokens

Communication between Plaid and DriveWealth occurs using processor tokens. These are identifiers that contain banking details and are securely scoped to allow only DriveWealth to view. You may be familiar with other types of tokens issued by Plaid that you use in your product today:
[block:parameters]
{
  "data": {
    "h-0": "Token type",
    "h-1": "Purpose",
    "0-0": "Public token",
    "0-1": "Temporarily stores details about a customer's banking relationship, for use in transit between their device and your infrastructure.",
    "1-0": "Access token",
    "1-1": "Stores details about a customer's banking relationship, for use from your infrastructure. Typically, a public token from Plaid Link is immediately converted into an access token, which is then stored.",
    "2-0": "Processor token",
    "2-1": "Allows DriveWealth to access details for a single bank account."
  },
  "cols": 2,
  "rows": 3
}
[/block]
After a customer connects their bank using [Plaid Link](https://plaid.com/docs/link/web/), a processor token can be generated at any time:
[block:code]
{
  "codes": [
    {
      "code": "curl \\\n  -H 'Content-Type: application/json' \\\n  -d '{\n    \"client_id\": \"PLAID_CLIENT_ID\",\n    \"secret\": \"PLAID_SECRET\",\n    \"access_token\": \"ACCESS_TOKEN\",\n    \"account_id\": \"ACCOUNT_ID\",\n    \"processor\": \"drivewealth\"\n  }' \\\n  -X POST \\\n  https://sandbox.plaid.com/processor/token/create\n\n# Response - this processor token should be sent to DriveWealth\n{\n  \"processor_token\": \"processor-sandbox-0asd1-a92nc\",\n  \"request_id\": \"[Unique request ID]\"\n}",
      "language": "curl"
    }
  ]
}
[/block]
Note that the account ID specified above will grant DriveWealth access to view only that individual bank account. As an example, if a customer logs in to Plaid Link using their Chase credentials, and has 4 checking accounts eligible for funding, you'll need to have the customer first specify just one of those accounts to use.

## Processor token best practices

* Continue to store only access tokens, not processor tokens
* Don't generate processor tokens if a customer is not planning to fund a DriveWealth-supported brokerage account

## Step-by-step

After processor tokens are generated, they can be used to create a Linked Bank Account with DriveWealth. The existing Create Bank Account API will accept a Plaid processor token, rather than explicit account and routing numbers:
[block:code]
{
  "codes": [
    {
      "code": "POST /back-office/bank-accounts\n{\n      \"userID\": \"bf0b650d-fe95...\",\n      \"bankAccountType\": \"CHECKING\", \n      \"bankAccountNickname\": \"Johns_Bank_Account\",\n      \"plaidProcessorToken\": \"processor-sandbox-0asd1-a92nc\",\n      \"plaidBankAccountID\": \"7jHbjgnwBsperkpZqzMPiQwmxKYvPxcgPug8Yt\"\n}\n\nResponse:\n{\n\t...\n\t\"id\": \"bank_d897...\",\n\t...\n}",
      "language": "json"
    }
  ]
}
[/block]
Later, these saved banking details can be referenced to create a deposit:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"accountNo\": \"DWWP000001\",\n  \"amount\": 101,\n  \"currency\": \"USD\",\n  \"type\": \"ACH_MANUAL\",\n  \"bankAccountID\": \"bank_d897...\",\n  \"note\": \"ACH Deposit\"\n}\n",
      "language": "json"
    }
  ]
}
[/block]
Alternatively, a processor token can be used in this endpoint directly. Refer to the [Create Deposit](ref:post_funding-deposits) API for full details. The same process works for [Create Withdrawal](ref:post_funding-redemptions).