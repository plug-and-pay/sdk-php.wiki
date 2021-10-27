## Basic

When retrieving multiple orders, you can load the same extra information as in [Show Orders](#Include Order extra informationhips). You can also specify filter parameters.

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
      ->affiliate_id(1234)
      ->checkout_id(1234)
      ->contract_id(1234)
      ->contract_type(...)
      ->country(...)
      ->direction(...)
      ->discount_code(...)
      ->email(...)
      ->has_bump(...)
      ->has_tax(...)
      ->include(...)
      ->invoice_status(...)
      ->is_deleted(...)
      ->is_first(...)
      ->is_hidden(...)
      ->is_upsell(...)
      ->limit(...)
      ->mode(...)
      ->page(...)
      ->payment_status(...)
      ->product_id(1234)
      ->product_tag(...)
      ->q(...)
      ->since_invoice_date(...)
      ->since_paid_at(...)
      ->sort(...)
      ->source(...)
      ->until_invoice_date(...)
      ->until_paid_at(...)
});
```
