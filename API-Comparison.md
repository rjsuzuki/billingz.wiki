## API Methods Table
The table below shows the equivalent method for each library.

|  Description of action         | Billingz      | Google        | Amazon        |
| ------------- | ------------- | ------------- | ------------- |
| "Get all products that are available to buy"	| queryInventory()	| querySkuDetails()	| getProductData() | 		
| "Buy a product" | startOrder() | launchBillingFlow()	| purchase() | 
| "Check for incomplete or pending transactions"	| queryOrders()	| queryPurchases() | getPurchaseUpdates(false) | 
| "Get all historical records of transactions"	| queryReceipts() | queryPurchaseHistory() | getPurchaseUpdates(true) | 
| "Consume a product" | calling validated() from the ValidatorCallback will automatically handle the consumption process for each library	| consume()	| notifyFulfillment() |


## Google 

### Purchase tokens and Order IDs
* Google Play tracks products and transactions using purchase tokens and Order IDs.

* A `purchase token` is a string that represents a buyer's entitlement to a product on Google Play. It indicates that a Google user is entitled to a specific product that is represented by a SKU. You can use the purchase token with the Google Play Developer API.

* An `Order ID` is a string that represents a financial transaction on Google Play. This string is included in a receipt that is emailed to the buyer. You can use the Order ID to manage refunds in the used in sales and payout reports.
Order IDs are created every time a financial transaction occurs. Purchase tokens are generated only when a user completes a purchase flow.

* For one-time products, every purchase creates a new purchase token. Most purchases also generate a new Order ID. The exception to this is when the user is not charged any money, as described in Promo codes.

## Amazon

* `Subscriptions and entitlements`: You will always receive a receipt for subscription and entitlement purchases.
* `Consumables`: If a consumable transaction is successful, and you record fulfillment information in Amazon’s systems (e.g. you call notifyFullfilment), you will not receive a receipt. In all other cases, you will receive a receipt for consumables. The method only returns fulfilled consumable purchases in rare cases, such as if an app crashes after fulfillment but before Amazon is notified, or if an issue occurs on Amazon's end after fulfillment. In these cases, you would need to remove the duplicate receipts so as not to over fulfill the item. When you deliver an item, record somewhere that you have done so, and do not deliver again even if you receive a second receipt.
* `Cancelled purchases`: You will receive a receipt for cancelled purchases of any type (subscription, entitlement, or consumable)
