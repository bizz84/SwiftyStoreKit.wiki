This helper can be used to retrieve the (encrypted) local receipt data:

```swift
let receiptData = SwiftyStoreKit.localReceiptData
let receiptString = receiptData.base64EncodedString(options: [])

// Do your receipt validation here...

```

However, the receipt file may be missing or outdated. You may need to [fetch the receipt](https://github.com/bizz84/SwiftyStoreKit/wiki/Fetch-Receipt-(encrypted)).