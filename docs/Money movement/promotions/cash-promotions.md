---
title: Cash Promotions
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
DriveWealth enables partners to be able to deposit money directly to customer accounts via their Cash Promotion Account. This Cash Promotion Account is fully funded by the partner and is owned/managed by the partner.

```json
POST /back-office/funding/deposits

{
  "accountNo": "DWBG000052",
  "amount": 5.00,
  "currency": "USD",
  "type": "CASH_PROMOTION" 
}
```
