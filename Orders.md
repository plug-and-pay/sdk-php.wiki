## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Show Order
To load more information see [Extra Information](#extra-information). You can also specify filter parameters.

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\FetchOrderService;

$client  = new Client($refeshToken);
$service = new FetchOrderService($client);

$order = $service->find(1);

$createdAt     = $order->createdAt();
$deletedAt     = $order->deletedAt();
$id            = $order->id();
$invoiceNumber = $order->invoiceNumber();
$isFirst       = $order->isFirst();
$isHidden      = $order->isHidden();
$invoiceStatus = $order->invoiceStatus();
$mode          = $order->mode();
$reference     = $order->reference();
$source        = $order->source();
$subtotal      = $order->subtotal()->value();
$total         = $order->total()->value();
$updatedAt     = $order->updatedAt()->value();
```

## Index Orders
To load more information see [Extra Information](#extra-information). You can also specify filter parameters.

```php
use \PlugAndPay\Sdk\Enum\OrderIncludes;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\FetchOrderService;

$client  = new Client($refeshToken);
$service = new FetchOrderService($client);

$orders = $service->include(OrderIncludes::BILLING, OrderIncludes::COMMENTS)->get();
```

### Filter Orders

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\FetchOrderService;

$client  = new Client($refeshToken);
$service = new FetchOrderService($client);

/** @var Order[] $orders */
$orders = $service->get(function(OrderFilter $filter) {
    $filter
      ->affiliateId(1234)
      ->checkoutId(1234)
      ->contractId(1234)
      ->contractType(\PlugAndPay\Sdk\Enum\ContractType::SUBSCRIPTION)
      ->country('NL')
      ->direction(\PlugAndPay\Sdk\Enum\Direction::DESC)
      ->discountCode('sale123')
      ->email('maarten.veenstra@example.net')
      ->hasBump(true)
      ->hasTax(true)
      ->invoiceStatus(\PlugAndPay\Sdk\Enum\InvoiceStatus::FINAL)
      ->isDeleted(true)
      ->isFirst(true)
      ->isHidden(true)
      ->isUpsell(true)
      ->limit(1)
      ->mode(\PlugAndPay\Sdk\Enum\OrderMode::LIVE)
      ->page(2)
      ->paymentStatus(\PlugAndPay\Sdk\Enum\PaymentStatus::PAID)
      ->productId(1234)
      ->productTag('color-blue')
      ->query('Piet Niet')
      ->sinceInvoiceDate(new DateTime())
      ->sincePaidAt(new DateTime())
      ->sort(\PlugAndPay\Sdk\Enum\OrderSortType::PAID_AT)
      ->source(\PlugAndPay\Sdk\Enum\OrderSource::API)
      ->untilInvoiceDate(new DateTime())
      ->untilPaidAt(new DateTime());
});
```

## Create Order
When creating an order, to load more information see [Extra Information](#extra-information).

```php
use \PlugAndPay\Sdk\Entity\Address;
use \PlugAndPay\Sdk\Entity\Billing;
use \PlugAndPay\Sdk\Entity\Comment;
use \PlugAndPay\Sdk\Entity\Item;
use \PlugAndPay\Sdk\Entity\Money;
use \PlugAndPay\Sdk\Entity\Order;
use \PlugAndPay\Sdk\Entity\Payment;
use \PlugAndPay\Sdk\Enum\OrderIncludes;
use \PlugAndPay\Sdk\Enum\PaymentStatus;
use \PlugAndPay\Sdk\Enum\TaxExempt;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\StoreOrderService;

$client  = new Client($refeshToken);
$service = new StoreOrderService($client);
$order = (new Order())
    ->taxExempt(TaxExempt::REVERSE)
    ->setTaxIncluded(true)
    ->setHidden(false)
    ->setBilling(
        (new Billing())
            ->setAddress(
                (new Address(...))
                    ->setCity(...)
                    ->setCountry(...)
                    ->setStreet(...)
                    ->setStreetSuffix(...)
                    ->setZipcode(...)
            )
            ->setCompany(...)
            ->setEmail('rosalie39@example.net')
            ->setFirstName('Bilal')
            ->setInvoiceEmail(...)
            ->setLastName('de Wit')
            ->setTelephone(...)
            ->setWebsite(...)
    )
    ->setComments([
        (new Comment())->setValue('the comment'),
    ])
    ->setItems([
        (new Item())
            ->setAmount(new Money(10.))
            ->setLabel('the-label')
            ->setQuantity(2)
            ->setTaxByRateId(123)
            ->setProductId(123),
    ])
    ->setPayment((new Payment())->setStatus(PaymentStatus::PROCESSING))
    ->setTags(['first_tag', 'second_tag']);

$order = $service->create($order);
$orderId = $order->id();
```

## Update Order
When creating an order, to load more information see [Extra Information](#extra-information).

```php
use \PlugAndPay\Sdk\Entity\Order;
use \PlugAndPay\Sdk\Enum\OrderIncludes;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\StoreOrderService;

$client  = new Client($refeshToken);
$service = new StoreOrderService($client);
$orderId = 12;

$order = $service->update($orderId, function(Order $order) {
    $order
        ->setTags(['first_tag', 'second_tag'])
        ->setPayment((new Payment())->setStatus(PaymentStatus::PROCESSING))
        ->setBilling(
            (new Billing())
                ->setEmail('rosalie39@example.net')
        )
})
```

## Delete Order :construction:

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\DeleteOrderService;

$client  = new Client($refeshToken);
$service = new DeleteOrderService($client);
$orderId = 12;

$service->delete($orderId)
```

## Extra Information

```php
use \PlugAndPay\Sdk\Enum\OrderIncludes;

$service
    ->include(
        OrderIncludes::BILLING,
        OrderIncludes::COMMENTS,
        OrderIncludes::ITEMS,
        OrderIncludes::PAYMENT,
        OrderIncludes::TAGS,
        OrderIncludes::TAXES,
    )
    ->find(1);
```

### Billing

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::BILLING)
    ->find(1);

$billing = $order->billing();

$company      = $billing->company();
$email        = $billing->email();
$firstName    = $billing->firstName();
$invoiceEmail = $billing->invoiceEmail();
$lastName     = $billing->lastName();
$telephone    = $billing->telephone();
$website      = $billing->website();
$city         = $billing->address()->city();
$country      = $billing->address()->country();
$street       = $billing->address()->street();
$streetSuffix = $billing->address()->streetSuffix();
$zipcode      = $billing->address()->zipcode();
```

### Comments

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::COMMENTS)
    ->find(1);

$comment = $order->comments()[0];

$createdAt = $comment->createdAt();
$id        = $comment->id();
$updatedAt = $comment->updatedAt();
$value     = $comment->value();
```

### Items

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::ITEMS)
    ->find(1);

$item = $order->items()[0];

$discount      = $item->discounts()[0]->amount()->value();
$discountCode  = $item->discounts()[0]->code();
$id            = $item->id();
$label         = $item->label();
$productId     = $item->productId();
$quantity      = $item->quantity();
$subtotal      = $item->subtotal()->value();
```

### Payment

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::PAYMENT)
    ->find(1);

$payment = $order->payment();

$orderId = $payment->orderId();
$paidAt  = $payment->paidAt();
$status  = $payment->status();
$url     = $payment->url();
```

### Tags

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::TAGS)
    ->find(1);

$tags = $order->tags();
```

### Taxes

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::TAXES)
    ->find(1);

// All taxes
$tax = $order->taxes()[0];
$tax->amount()->value()
$tax->rate()->percentage()

// Tax per item
$item = $order->items()[0];
$itemTaxValue      = $item->tax()->amount()->value();
$itemTaxPercentage = $item->tax()->rate()->percentage();
```
