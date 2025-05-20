---
title: Create Session Token
excerpt: >-
  Creates a session token for an implementer to utilize for subsequent API
  requests.
api:
  file: authentication-apis.json
  operationId: post_auth-tokens
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:callout]
{
  "type": "info",
  "title": "Authentication FAQs",
  "body": "1. **What's the TTL?**\nEvery generated access_token has a 60min (1hr) expiry time.\n\n2. **Can i have multiple active auth tokens at the same time?**\nYes, requesting for a new token does not expire the previously retrieved token. Every token's expiry time (60 mins) is always determined by when it was initially requested.\n\n3. **What's the rate limit?**\nToken should be cached and recycled. So no more than 5-10 Api calls per hour is expected.\n\n4. **Can we get multiple pairs of clientID and clientSecret?**\nDue to the nature of the authentication model, you shouldn't be requiring more than 1 pair, however, if absolutely needed, we can provision accordingly. Please contact DriveWealth if this is a requirement.\n\n5. **How do i use the retrieved auth token?**\nYou'll pass it into the header of all API calls as \"Authorization\": \"Bearer {access_token}\""
}
[/block]