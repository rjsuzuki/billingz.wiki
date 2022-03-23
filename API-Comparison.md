|  Description of action         | Billingz      | Google        | Amazon        |
| ------------- | ------------- | ------------- | ------------- |
| "Get all products that are available to buy"	| queryInventory()	| querySkuDetails()	| getProductData() | 		
| "Buy a product" | startOrder() | launchBillingFlow()	| purchase() | 
| "Check for incomplete or pending transactions"	| queryOrders()	| queryPurchases() | getPurchaseUpdates(false) | 
| "Get all historical records of transactions"	| queryReceipts() | queryPurchaseHistory() | getPurchaseUpdates(true) | 
| "Consume a product" | calling validated() from the ValidatorCallback will automatically handle the consumption process for each library	| consume()	| notifyFulfillment() |