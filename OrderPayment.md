## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Show

The OrderService->findPayment() method can extract a single Order Payment model.

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\OrderService;

$client = new Client(self::KEY, self::URL);
$service = new OrderService($client);

$paymentId = 14;

$payment = $service->findPayment($paymentId);
```

## Update

The OrderService->updateOrderPayment() method can extract a single Order Payment model.

```php
$client = new Client(self::KEY, self::URL);
$service = new OrderService($client);

$paymentId = 14;
 
$payment = $service->updateOrderPayment($paymentId, function (Payment $orderPayment) {
    $orderPayment->setStatus(PaymentStatus::OPEN);
});
```