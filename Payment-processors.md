Champaign currently supports two different payment processors for processing both one-off donations (transactions) and recurring donations (subscriptions) - [Braintree](https://braintreegateway.com) for credit and debit card payments, and [GoCardless](https://gocardless.com/) for direct debit donations (popular in Europe).

Local development, as well as staging and feature/testing environments use the sandbox credentials for both payment processors (we don't process real donations on those environments). Only production uses the production credentials.

## Braintree
Champaign integrates with Braintree through Braintree's [Ruby sdk](https://developers.braintreepayments.com/guides/transactions/ruby) and [hosted fields](https://developers.braintreepayments.com/guides/hosted-fields/overview/javascript/v2). Transactions created through Braintree are persisted locally using the `Payment::Braintree::Transaction` model, and subscriptions using the `Payment::Braintree::Subscription` model. We also persist `Payment::Braintree::Customer` and `Payment::Braintree::PaymentMethod` for customers who consent to persisting their details in the Braintree vault. Having a persisted payment method is necessary for some features such as one-click donations (donations made directly through donations links in email bodies) and express donations (donations using persisted payment methods).

We also process several webhooks from Braintree, in order to persist subscription charges (each subscription charge creates a `Payment::Braintree::Transaction` that's associated with the subscription through a foreign key) and e.g. to persist failed recurring donation payments on ActionKit, where we have set up automatic emails to members who have subscriptions that fail to charge multiple times (e.g. to reactivate them by getting them to update their payment card details).

## GoCardless
Champaign integrates with GoCardless through the [gocardless_pro](https://github.com/gocardless/gocardless-pro-ruby) gem developed by GoCardless. It's a wrapper around their REST API - you can find the docs [here](https://developer.gocardless.com/api-reference/#core-endpoints-customers).
