# Welcome to the billingz wiki!

# Version History

[Release History and Notes](https://github.com/rjsuzuki/billingz/releases)

# Code Documentation

[Click here to view full documentation](https://rjsuzuki.github.io/billingz/)


# Amazon AppStore

* [Amazon In-App Purchasing Docs](https://developer.amazon.com/docs/in-app-purchasing/iap-overview.html)

* [Release Notes](https://developer.android.com/google/play/billing/release-notes)

# Google Play

* [Google Play Billing Library Docs](https://developer.android.com/google/play/billing/integrate)

* [Release Notes](https://developer.android.com/google/play/billing/release-notes)

### Purchase tokens and Order IDs
Google Play tracks products and transactions using purchase tokens and Order IDs.

A `purchase token` is a string that represents a buyer's entitlement to a product on Google Play. It indicates that a Google user is entitled to a specific product that is represented by a SKU. You can use the purchase token with the Google Play Developer API.

An `Order ID` is a string that represents a financial transaction on Google Play. This string is included in a receipt that is emailed to the buyer. You can use the Order ID to manage refunds in the used in sales and payout reports.
Order IDs are created every time a financial transaction occurs. Purchase tokens are generated only when a user completes a purchase flow.

For one-time products, every purchase creates a new purchase token. Most purchases also generate a new Order ID. The exception to this is when the user is not charged any money, as described in Promo codes.
