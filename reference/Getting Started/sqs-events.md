---
title: Events via SQS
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
DriveWealth leverages Amazon Simple Queue Service (SQS) to asynchronously notify integrators about different changes in the system (ex. an order status being updated). 

SQS is an Amazon-hosted queue that allows DriveWealth to publish messages to and subsequently allow integrators to read messages. To learn more about SQS, see [here](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html). By taking advantage of these event notifications, our integrators can greatly reduce the total number of API requests made to the DriveWealth infrastructure.

## Getting access

To get access to an SQS queue, you'll need to supply DriveWealth with the ARN of an IAM role or IAM user. To learn more about creating an IAM roles or IAM users, see [here](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-setting-up.html).

User Example: `arn:aws:iam::123456789012:user/JohnDoe`
Role Example: `arn:aws:iam::123456789012:role/service-role/dw_sdx_sqs_role`

If a partner does not use SQS they can receive similar information by calling the DriveWealth REST APIs. Web hooks and other integration techniques are not available; partners must use SQS or the APIs.

## Example of Events

DriveWealth publishes events for many internal resource changes. Each event object is structured in similar fashion.
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"id\": \"event_215cffec-112b-17fd-8c64-36ef645d9e99\",\n    \"type\": \"orders.completed\",\n    \"timestamp\": \"2023-01-12T14:30:02.239726118Z\",\n    \"payload\": {\n        \"id\": \"KA.7d7e5fe8-12dc-468c-b96f-a111e3c708c6\",\n        \"orderNo\": \"KAXG000111\",\n        \"type\": \"MARKET\",\n        \"side\": \"SELL\",\n        \"status\": \"FILLED\",\n        \"symbol\": \"C\",\n        \"averagePrice\": 49.02,\n        \"averagePriceRaw\": 49.02,\n        \"totalOrderAmount\": 49.02,\n        \"cumulativeQuantity\": 1,\n        \"quantity\": 1,\n        \"fees\": 2.99,\n        \"orderExpires\": \"2023-01-12T21:00:00.000Z\",\n        \"createdBy\": \"88b65bf4-9b68-4231-93b8-b6839fec110c\",\n        \"userID\": \"88b65bf4-9b68-4231-93b8-b6839fec110c\",\n        \"accountID\": \"88b65bf4-9b68-4231-93b8-b6839fec110c.1635269702783\",\n        \"accountNo\": \"TTC000005\",\n        \"created\": \"2023-01-12T13:59:01.778Z\",\n        \"lastExecuted\": \"2023-01-12T14:30:02.091Z\",\n        \"lastPrice\": 49.02,\n        \"lastShares\": 1,\n        \"lastMarket\": \"TH\"\n    }\n}",
      "language": "json",
      "name": "order.completed"
    }
  ]
}
[/block]
### Handling non-sequential Events

Due to the standard, asynchronous queue structure it's highly likely that Events will be received out of sequence. For example: a `FILLED` status `orders.completed` event may be received prior to a `PARTIAL_FILL` `orders.updated` event. To account for this discrepancy, consider where you may need to implement logic handling to determine whether or not to internalize a certain Event, or to ignore one.