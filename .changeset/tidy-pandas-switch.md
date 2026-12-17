---
'@shopify/hydrogen': patch
---

Fix `createCartHandler` caching the first cart ID for the whole request. The handler now re-reads the cart ID from the session on every `getCartId()` call, so a cart ID that changes mid-request is picked up, while still remembering a cart created during the request.
