Right now, there are several third party integrations that Champaign depends on (and will not work properly without). We'd love to work around third party dependencies in a way that allows you to either plug in a third party service or a service that you host and maintain yourself, but with our limited capacity, we haven't been able to maintain the application in such a way. Should you want to help us with that work, please get in touch.

The third party services Champaign needs to operate right now are:
* [ActionKit](https://roboticdogs.actionkit.com/docs/manual/api/rest/overview.html) - at SumOfUs, we use ActionKit to send our mailings, and our analysts use the ActionKit database for their queries
* [ShareProgress](https://www.shareprogress.org/) - you can find their API docs [here](https://docs.google.com/document/d/1f1Jktt4gk9b3qugH8h-3bj6DoijQ3_6-RxUw5uq7DWU/edit) - for optimizing Facebook, Twitter and email shares
* Payment processors:
  * [Braintree](https://www.braintreepayments.com/) - for card payments (debit/credit)
  * [GoCardless](https://gocardless.com/) - for direct debit payments

# ActionKit
# ShareProgress
# Payment processors
The payment processors are covered in more detail in their own section [on this wiki page](https://github.com/SumOfUs/Champaign/wiki/Payment-processors).


ActionKit and ShareProgress.

Also cover the SP stats service and the ActionKit worker but document those more thoroughly in their own repos. Cover what you need for local development (e.g. you don't need to run the AK worker).