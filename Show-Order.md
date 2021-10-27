### Show Order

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

#### Include Order Relationships

All possible relationships:
```php
$service
    ->include(
        \PlugAndPay\Sdk\Enum\OrderIncludes::BILLING,
        \PlugAndPay\Sdk\Enum\OrderIncludes::COMMENTS,
        \PlugAndPay\Sdk\Enum\OrderIncludes::ITEMS,
        \PlugAndPay\Sdk\Enum\OrderIncludes::PAYMENT,
        \PlugAndPay\Sdk\Enum\OrderIncludes::TAGS,
        \PlugAndPay\Sdk\Enum\OrderIncludes::TAXES,
    )
    ->find(1);
```

#### Include Order Billing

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

#### Include Order Comments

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

#### Include Order Items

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

#### Include Order Payment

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

#### Include Order Tags

```php
$order = $service
    ->include(\PlugAndPay\Sdk\Enum\OrderIncludes::TAGS)
    ->find(1);

$tags = $order->tags();
```

#### Include Order Taxes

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