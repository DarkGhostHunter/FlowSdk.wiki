# Services

In this section you will find what each Service does, and what options are available.

## Payments

The Payment process is simple: the user will be sent to Flow to pay, and it will return to your application once resolved. As soon the payment is resolved in Flow (authorized, rejected, aborted, etc), Flow will hit the Webhook asynchronously.

### Committing a Payment

To commit a Payment, make it and issue the needed information:

```php
<?php

$payment = $flow->payments()->make([
    'commerceId'        => 'appPayment#1', 
    'subject'           => 'Game Console',  
    'currency'          => 'clp',
    'amount'            => 59990,
    'email'             => 'buyer@email.com',
    'paymentMethod'     => 'webpay',
    'webhook'           => '/webhooks/confirmation',
    'optional'          => [
        'foo' => 'bar'
    ]
]);

// Send the payment information to Flow 
$response = $payment->commit();
```

When you're ready to submit the Payment Order to Flow, call `commit()` as seen above. You can also do `makeAndCommit()` to commit it instantly, saving you some lines of code without destroying the Payment resource you have created.

```php
<?php

$payment = $flow->payments()->makeAndCommit([
    'amount' => 9990,
    // ...
]);

echo $payment->amount; // 9990

echo $payment->getResponse()->token; // 2d02kasd48g9d88f73...
```

Either way, you will receive a response from Flow. If its a success, a `token` and an `url` will be returned along with the `response` generated.

Use the `url` along with the `token` to issue a HTTP GET request to redirect the user to the payment gateway. You can use the handy `getRedirect()` method to get the full composed URL with the included token.

```php
<?php

$url = $response->getRedirect(); // http://flow.cl/payment?token=2d02kasd...

return App::redirect($url);
```

> If your payment isn't a success, you will receive a `FlowTransactionException` including the error details.

##### Creating an Email Payment

Emails Payments are the same as normal Payments, but Flow will **additionally** send an Email to the User with the link to pay.

There are three key differences:
 
* There is no option to use the `paymentMethod` of your choice, the User will decide how to pay for himself with all the available method of your Flow account.
* Flow **will not** redirect back to your Application, instead it will ask to register in Flow. 
* Payment can be reminded for *X* number of days if not paid, *Y* days after it was issued. Default is 5 days, after 1 day made (max 3).

```php
<?php

$paymentByEmail = $flow->payments()->makeByEmail([
    // ...
    'forwardDaysAfter'  => 10,
    'forwardTimes'      => 3,
]);

// Send the payment information to Flow 
$response = $paymentByEmail->commit();
```

### Retrieving a Payment 

Once your user ends the payment process, Flow will asynchronously issue a HTTP POST Request to your app, using the previously declared Webhooks defaults or present in your resource attributes.

When Flow returns to your application, you will receive the `token` through a HTTP POST Request. You can get the status of it with `get()` and the `token`:

```php
<?php

namespace App;

use DarkGhostHunter\FlowSdk\Flow;

$flow = Flow::make('production', [
    'apiKey'    => '1F90971E-8276-4715-97FF-2BLG5030EE3B',
    'secret'    => 'f8b45f9b8bcdb5702dc86a1b894492303741c405',
]);

$payment = $flow->payments()->get($_POST['token']);
```

Of course, you can also retrieve the payment by your order Id using `getByCommerceOrder()` or `getByCommerceId()`. Both are the same.

```php
<?php

namespace App;

use DarkGhostHunter\FlowSdk\Flow;

$flow = Flow::make('production', [
    'apiKey'    => '1F90971E-8276-4715-97FF-2BLG5030EE3B',
    'secret'    => 'f8b45f9b8bcdb5702dc86a1b894492303741c405',
]);

$payment = $flow->payments()->getByCommerceOrder('myOrder#123');
```

## Refunds

The process is almost the same as a Payment, but there is no URL to redirect back the User, only a Webhook which will fire from Flow when the refund process ends in their system.

Refunds should be managed by your system internally, like in and Admin panel. **Do not expose refund creation to the end user**, or they will be able to issue and **approve refunds without your knowledge**.

Also, Refunds **must** be associated to a previously done transaction using its `commerceOrder` or `flowOrder`.

### Creating a refund

The most easiest way to make a refund is to locate the Payment and use the `refund()` method. By default, the refund should be made by the total Payment amount but it can be lower.

```php
<?php

$refund = $flow->refund()->make([
    'commerceTrxId'  => 'myCommerceOrder#1235',
    //...
]);

// Save the refund information in Flow 
$refund->save();

// Or just create the refund right away
$otherRefund = $flow->refund()->create([
    'flowTrxId' => 122767
]);
```

### Retrieving the Refund (by its token)

When a Refund is created, Flow will hit your Webhook using a `token`. To retrieve the Refund you will need this token.

```php
<?php

$refund = $flow->refund()->get('sd6weg5fhy1fgs9ee...');
```

> The only way to retrieve a refund is with the `token`. Refunds are not available to retrieve by its `flowRefundOrder` or even the `commerceOrder` or `flowOrder` they belong.

## Customers

Customers in Flow exists for the sole purpose of Subscriptions and Plans. By creating a Customer, Flow can bill a particular user for the subscriptions he has.

### Creating a Customer

Customer are created, not commited, so you can use `create()` to send it right away, or use `make()`, edit it, and persist it with `save()`.

```php
<?php 

// Instance a customer so we can edit save it later
$customer = $flow->customer()->make([
    'name' => 'John Doe',
    'email' => 'johndoe@email.com',
]);

$customer->externalId = 'appUserId#1';

// Save it, and it is a success, echo a message
if ($customer->save()) {
    echo 'The customer in flow has been saved succesfully';
}

// Directly create another customer
$otherCustomer = $flow->customer()->create([
    'name' => 'Michael Doe',
    'email' => 'michaeldoe@email.com',
    'externalId' => 'appUserId#2',
]);
```

### Retrieving a Customer

You simply use `get()` with the `customerId`.

```php
<?php 

// Retrieve a Customer and then update it
$customer = $flow->customer()->get('cus_onoolldvec');
```

> Currently there is no way to retrieve the Customer by your `externalId`. It's recommended to persist the `customerId` and associate it to your local customer or user records. 

### Updating a Customer

To edit a Customer, you can retrieve it and then update its attributes, or update directly the resource using its `customerId`.

```php
<?php 

// Retrieve a Customer and then update it
$customer = $flow->customer()->get('cus_onoolldvec');

$customer->externalId = 'appUserId#2';

if ($customer->save()) {
    echo 'The customer in flow has been updated successfully';
}

// Directly update a customer
$otherCustomer = $flow->customer()->update('cus_onoolldvec', [
    'externalId' => 'appUserId#32'
]);
```

### Deleting a Customer

To delete a Customer, you can delete it after retrieval, or directly so issuing the `customerId`.

```php
<?php 

// Retrieve a Customer and then delete it
$customer = $flow->customer()->get('cus_onoolldvec');

$customer->externalId = 'appUserId#2';

if ($customer->delete()) {
    echo 'The customer in flow has been deleted successfully';
}

// Directly delete a customer
$otherCustomer = $flow->customer()->delete('cus_onoolldvec');
```

### Listing of Customers

To list the Customers, use the `getPage()` method.

You will get a response as an object. Every Item (Resource) will be inside it, while the `total`, `page`, and `hasMore` data will be available as properties.

```php
<?php 

// Retrieve the second page of customers, from the 20 to the 29.
$customers = $flow->customer()->getPage(2);

echo $customers->total; // 200
echo $customers->page; // 2,
echo $customers->hasMore; // true

foreach ($customers as $key => $customer) {
    echo $key; // 20, 21, 22,... 29
}
```

You can access the `$customers` as an array. The key of each item will be its order number relative to the total items.

### Register a Credit Card for the Customer

This is a little tricky. You can retrieve the customer and send him to register a Credit Card, or directly doing so with its `customerId` and `url_return`.

This action is committed instantly:

```php
<?php 

$response = $flow->customer()->registerCard(
    'cus_onoolldvec',
    'http://myapp.com/flow/card/registered'
);

$url = $response->getRedirect(); // http://flow.com/payment?token=2d02kasd...

return App::redirect($url);
```

You can also use the retrieved customer directly, but more slower as it needs to retrieve the customer first.

```php
<?php 

$customer = $flow->customer()->get('cus_onoolldvec');

$response = $customer->registerCard('http://myapp.com/flow/card/registered');

$url= $response->getRedirect(); // http://flow.com/payment?token=2d02kasd...

return App::redirect($url);
```

**Notes**:

* If the user already has a Credit Card registered, sending him to register another will replace the old Card.
* If the user already had a Credit Card registered, but aborted/rejected the registration, the response may be empty but the old credit card won't be removed.
* You can register Credit Card even if the Customer has been deleted (an error, perhaps?). Anyway, you won't be able to unregister it.

### Get the Credit Card registration

As with payments, you can get if the Customer as a Credit Card registered successfully or not using `getCard()` and the `token` returned when Flow redirects the user to your application.

```php
<?php 

$registration = $flow->customer()->getCard('0jsd2a9sd2uasd...');

echo $registration->status; // 1
echo $registration->last4CardDigits; // 0366
```

### Removes a Credit Card from the Customer

Just simply call `unregisterCard` on the `customer()` service or the customer itself.

Here, the response will be the Customer resource affected.

```php
<?php 

$customer = $flow->customer()->unregisterCard('cus_onoolldvec');

$otherCustomer = $customer->unregisterCard();

if (!$otherCustomer->creditCardType) {
    echo 'Your Credit Card has been unregistered successfully';
} 
```

### Charge

To make a recurrent charge to a Customer, the customer will need to have a Credit Card registered in Flow, where the charges will be issued, or reversed.

If the Customer doesn't have a Credit Card registered, Flow will issue a Email payment by default.

```php
<?php 

$charge = $flow->customer()->charge([
    'customerId' => 'cus_onoolldvec',
    'amount' => 9990,
    'subject' => 'Game Console',
    'commerceOrder' => 'automatic_charge#325',
]);

$customer = $flow->customer()->get('cus_onoolldvec');

$charge = $customer->charge([
    'amount' => 9990,
    'subject' => 'Joystick',
    'commerceOrder' => 'automatic_charge#325',
]);
```

### Reverse (Refund) Charge

To Reverse a charge, you need the `commerceOrder` or de `flowOrder`. 

Refunds can be done as long the charge was issued **before the 2:00 PM (America/Santiago) of the next day**. This package won't let you reverse a charge if it detects that is being done after the time limit to avoid throwing an Exception.

By default, this uses the `commerceOrder` of the charge to issue a refund. You can use `reverseChargeByFlowOrder()` to do it with the `flowOrder` of the charge.

```php
<?php 

// Reverse the charge made 
$charge = $flow->customer()->reverseCharge('automatic_charge#325');

// Reverse another charge 
$charge = $flow->customer()->reverseChargeByFlowOrder(3567899);
```

### List all Charges made to a Customer

As with the customer pagination, you can get all the charges made to the customer using `getChargesPage()`.

```php
<?php 

// Get the charges made to a customer
$charges = $flow->customer()->getChargesPage('cus_onoolldvec', 2);

// Let's get another customer 
$customer = $flow->customer()->get('cus_onoolldvec');

// And find its charges
$otherCharges = $customer->getChargesPage(1);
```

You can use custom filters to pass to the Flow API using an array as third (or second) parameter:

```php
<?php 

// Get the charges made to a customer
$charges = $flow->customer()->getChargesPage('cus_onoolldvec', 2, [
    'filter' => 'Automatic charges',
    'status' => '1',
    'fromDate' => '2018-01-01',
]);

// Let's get another customer 
$customer = $flow->customer()->get('cus_onoolldvec');

// And find its charges
$otherCharges = $customer->getChargesPage(1, [
   'filter' => 'Automatic charges',
   'status' => '1',
   'fromDate' => '2018-01-01',
]);
```

## Plans

Plans are resources where a customer can subscribe to, using a Subscription (more on that later). They can have a trial period, and have a charging interval.

You can create, retrieve, update, delete and list your plans.

### Creating a Plan

To create a plan, just issue the needed attributes. Again, you can make it and then save it, or create it right away.

```php
<?php 

// Make a Plan
$plan = $flow->plan()->make([
    'planId' => 'MyPlanId#1',
    'name' => 'My Plan',
    'amount' => 9900,
    'interval' => 1,
]);

// Save the plan 
if ($plan->save()) {
    echo "The plan $plan->name has been created";
}

// Let's create another plan
$otherPlan = $flow->plan()->create([
    'planId' => 'MyPlanId2',
    'name' => 'My Plan 2',
    'amount' => 19900,
    'interval' => 2,
]);
```

**Caveats**
* Don't use special characters in your `planId`. The API may be unable to retrieve it successfully, like `myplan##!!2`. Please don't. Just. Don't.

### Retrieving a Plan

To retrieve a plan, use the `get()` method along with the `planId` of your plan.

```php
<?php 

// Retrieve a Plan
$plan = $flow->plan()->get('MyPlanId#1');
```

### Updating a plan

You can edit almost every attribute of the plan as long there is no subscriptions to it. Otherwise, only the `trial_period_plan` will be available to update.

Since there is no way to know if the plan has subscriptions using `$flow->plan->update()`, you will get an error if you're trying to update more than the `trial_period_plan` if the plans has subscriptions.


```php
<?php 

// Retrieve a Plan and then update it
$plan = $flow->plan()->get('MyPlanId#1');

$plan->trial_period_days = 5;

if ($plan->save()) {
    echo "The $plan->name has been updated successfully";
}

// Directly update a Plan
$otherPlan = $flow->plan()->update('MyPlanId#2', [
    'trial_period_days' => 2
]);
```

**Caveats**
* You can still update a Plan if it has been deleted.

### Deleting a Plan

Deleting a Plan means that no new subscriptions will be available for that Plan. All other customers already subscribed to that plan will continue subscribed until these are cancelled or ended.

```php
<?php 

// Retrieve a Plan and then delete it
$plan = $flow->plan()->get('MyPlanId#1');

if ($plan->delete()) {
    echo "The $plan->name has been deleted successfully";
}

// Directly delete a Plan
$otherPlan = $flow->plan()->delete('MyPlanId#2');
```

### Listing the Plans

To list all the plans, use the `getPage()` method.

```php
<?php 

// Retrieve the second page of customers, from the 20 to the 29.
$plans = $flow->plan()->getPage(2, [
    'filter' => 'My Plan Name',
    'status' => 1,
]);

echo $plans->total; // 30
echo $plans->page; // 2,
echo $plans->hasMore; // true

foreach ($plans as $key => $plan) {
    echo $key; // 20, 21, 22,... 29
}
```

## Subscriptions

Subscriptions hook the Plan to a Customer. This has when it starts, trial days, and discounts applied to it.

### Creating a Subscription

To create Subscription, use the `make()` and `save()` methods, or just create right away with `create()`.


```php
<?php 

// Instance a customer so we can edit save it later
$subscription = $flow->subscription()->make([
    'planId' => 'MyAppPlan#1',
    'customerId' => 'cus_eblcbsua2g',
    'subscription_start' => '2018-01-01',
]);

// Save it, and it is a success, echo a message
if ($subscription->save()) {
    echo 'The subscription has been created succesfully';
}

// Directly create another customer
$otherSubscription = $flow->subscription()->create([
    'planId' => 'MyAppPlan#2',
    'customerId' => 'cus_ebc41b6ua2g',
    'subscription_start' => '2018-01-01',
]);
```

> Subscriptions are not unique. If a customer subscribes again to a plan, he will be charged again the same plan.

> It's recommended to save the `subscriptionId` in your systems so you can later retrieve it. 

### Retrieving a Subscription

To retrieve a subscription just issue the `subscriptionId`.

Additionally to the Subscription information, an `invoices` property will be declared with all the invoices made to that Subscription. 

```php
<?php 

// Retrieve a Subscription and then update it
$subscription = $flow->subscription()->get('sus_azcyjj9ycd');

$subscription->trial_period_days = 5;

if ($subscription->save()) {
    echo 'The subscription has been updated successfully';
}

// Directly update a Subscription
$otherPlan = $flow->subscription()->update('sus_azcyjj9ycd', [
    'trial_period_days' => 2
]);
```

### Updating a Subscription Trial Period

The only attribute you can edit after a Subscription is created is its trial period, as long the subscription has not started. Otherwise, you won't be able to update it.

```php
<?php 

// Retrieve a Subscription and then update it
$subscription = $flow->subscription()->get('sus_azcyjj9ycd');

$subscription->trial_period_days = 5;

if ($subscription->save()) {
    echo 'The subscription has been updated successfully';
}

// Directly update a Subscription
$otherPlan = $flow->subscription()->update('sus_azcyjj9ycd', [
    'trial_period_days' => 2
]);
```

### Cancelling a Subscription

To cancel a subscription, you can use `cancel()` instead of `delete()`.

Optionally, you can set to `true` the `at_period_end` if you want to cancel it immediately, otherwise the subscription will end until the last day subscribed.

```php
<?php 

// Retrieve a Subscription and then update it
$subscription = $flow->subscription()->get('sus_azcyjj9ycd');

if ($subscription->cancel()) {
    echo 'The subscription has been updated successfully';
}

// Directly delete a Subscription
$otherPlan = $flow->subscription()->cancel('sus_azcyjj9ycd', true);
```


### Listing all Subscriptions for a Plan

You can use `getPage()` along with the `planId` you want to retrieve. You can also add `filter` and `status` properties:

```php
<?php 

// Retrieve the second page of customers, from the 20 to the 29.
$subscriptions = $flow->subscription()->getPage(2, [
    'planId' => 'myPlanId#1',
    'filter' => 'John Doe',
    'status' => 1,
]);

echo $subscriptions->total; // 30
echo $subscriptions->page; // 2,
echo $subscriptions->hasMore; // true

foreach ($subscriptions as $key => $subscription) {
    echo $key; // 20, 21, 22,... 29
}
```

### Attaching a Discount to the Subscription

To add a Discount, or replace it for a new one, use the `attachDiscount()`, with the `couponId` you want to attach.

```php
<?php 

// Retrieve a Subscription and then attach a Discount to it
$subscription = $flow->subscription()->get('sus_d9wgd7w8x3');

$subscription->attachDiscount(166);

// Attach a Discount to another Subscription
$otherSubscriptions = $flow->subscriptions()
->attachDiscount('sus_azcyjj9ycd', 167);
```

> While a Subscription can show multiple discounts applied, only one coupon can be attached to a Subscription. Attaching a Coupon to a Subscription that has already one will replace the one active (usually, the last by its id). 

### Detaching a Discount from the Subscription

To detach a Discount from the Subscription, use the `detachDiscount()`, which will delete all discounts for the next subscription invoice.

```php
<?php 

// Retrieve a Subscription and then attach a Discount to it
$subscription = $flow->subscription()->get('sus_d9wgd7w8x3');

$subscription->detachDiscount();

// Attach a Discount to another Subscription
$otherSubscriptions = $flow->subscriptions()
->detachDiscount('sus_azcyjj9ycd');
```

## Coupons

Coupons are discounts applicable to Subscriptions or Customers.

### Creating a Coupon

To create a Coupon you will need a name and some parameters depending on how you want it to work.

```php
<?php

$coupon = $flow->coupon()->create([
    'name' => 'My First Coupon',
    'percent_off' => 10.22,
    'currency' => 'CLP',
    // ...
]);
```

### Retrieve a Coupon

Simply use `get()` with the ID of the Coupon to retrieve.


```php
<?php 

// Retrieve a Coupon
$coupon = $flow->coupon()->get(166);
```

### Updating  a Coupon name

The only editable attribute in a Coupon is its name.

```php
<?php 

// Retrieve a Coupon and then update it
$coupon = $flow->coupon()->get(166);

$coupon->name = 'Super Good Discount';

if ($coupon->save()) {
    echo 'The coupon has been updated successfully';
}

// Directly update a Coupon
$otherCoupon = $flow->coupon()->update(166, [
    'name' => 2
]);
```

### Deleting a Coupon

Just issue the ID of the Coupon.

```php
<?php 

// Retrieve a Coupon and then delete it
$coupon = $flow->coupon()->get(166);

$coupon->delete();

// Directly delete a Coupon
$otherCoupon = $flow->coupon()->delete(166);
```

### Listing the Coupons

You can get a list of all the coupons in Flow for your account, and apply a filter by name or status, using `getPage()`.


To list all the plans, use the `getPage()` method.

```php
<?php 

// Retrieve the second page of customers, from the 20 to the 29.
$coupons = $flow->coupon()->getPage(2, [
    'filter' => 'Coupon Name',
    'status' => 1,
]);

echo $coupons->total; // 30
echo $coupons->page; // 2,
echo $coupons->hasMore; // true

foreach ($coupons as $key => $coupon) {
    echo $key; // 20, 21, 22,... 29
}
```

## Invoices

Invoices are like Payments or Charges, but these are related to the Subscriptions. These are automatically issued to the Customer depending on the Plan he is subscribed.

For that reasons, you can only retrieve an Invoice, or reverse it as long its payment pending.

### Retrieving an Invoice

Just use `get()` and the ID of the Invoice.

```php
<?php 

// Retrieve the Invoice
$invoice = $flow->invoice()->get(1034);
```

> The Invoices can be retrieved getting the Subscription.

### Cancelling (Refunding) an Invoice
  
To Refund an Invoice, you need the ID of it. All Invoices can be cancelled as long they're not paid.


```php
<?php 

// Cancel (Refund) the Invoice
$invoice = $flow->invoice()->cancel(1034);
```

## Settlements

Settlements are just the payment settlements issued by Flow to your commerce. Being a read-only resource, you can only retrieve them.

> **Don't use these Service on public-facing parts of your application**. Otherwise, everyone will be able to see the payments issued to your commerce.  

### Retrieving a Settlement

There are two ways to retrieve a Settlement: by its ID using `get()`, and by its settled date using `getByDate()`.

```php
<?php 

// Retrieve a Settlement
$settlement = $flow->settlement()->get(1001);

// Retrieve a Settlement by the date it was settled
$otherSettlement = $flow->settlement()->getByDate('2018-01-01');
```