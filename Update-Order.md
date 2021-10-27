## Basic
When updating an order, you can load the same extra information as in [Show Orders](#Include Order extra informationhips).

```php
use \PlugAndPay\Sdk\Entity\Order;
use \PlugAndPay\Sdk\Enum\OrderIncludes;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\StoreOrderService;

$client  = new Client($refeshToken);
$service = new StoreOrderService($client);
$orderId = 12;

$order = $service->update($orderId, function(Order $order) {
    $order->setTags(['first_tag', 'second_tag']);
})
```
