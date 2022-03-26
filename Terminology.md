## Billing API Terminologies ### 
|  Term         | Billingz      | Google        | Amazon        |
| ------------- | ------------- | ------------- | ------------- |  
| Product	|Product	| Product	| Product       |
| Consumable	| Consumable	| Consumable	| Consumable    |
| NonConsumable | NonConsumable | NonConsumable | Entitlement   |
| Subscription	| Subscription  | Subscription  | Subscription  |
| Identifier of a Product |Sku | Sku | Sku |
| Financial Transaction | Order	| Purchase | PurchaseResponse |
| Identifier of a Financial Transaction |Order ID | Order ID | Receipt ID
| Proof of Purchase | Receipt | Purchase | Receipt |
| Identifier of a Proof of Purchase | Entitlement | Purchase Token | Receipt ID |

## Products / SKUs

|  Type         | Definition      | Example |
| ------------- | ------------- | ------------- |
| Consumables | Individual products that can be purchased multiple times. | User purchases in-game coins for a mobile game |
| NonConsumables | Individual products that are only purchased once. Ever. | User purchases a new "skin" costume for a game character. Ownership is permanent. | 
| Subscriptions | Individual products that auto-renew on a given time period. | User upgrades from a free account to a paid account billed on a monthly basis.  | 