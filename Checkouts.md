## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Index

The CheckoutService->get() method extracts all Checkout models.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\CheckoutService;

$client = new Client($token);
$service = new CheckoutService($client);

$checkouts = $service->get();
```

## Show

The CheckoutService->find() method extracts one Checkout model.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\CheckoutService;

$client = new Client($token);
$service = new CheckoutService($client);

$checkout = $service->find($id);
```

## Store

The CheckoutService->create() method creates a new Checkout model.

```php
use PlugAndPay\Sdk\Model\Checkout;
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\CheckoutService;

$client = new Client($token);
$service = new CheckoutService($client);

$checkout = (new Checkout())
    ->setIsActive(true)
    ->setIsExpired(false)
    ->setName('Checkout Name')
    ->setPreviewUrl('https://preview-url.com')
    ->setPrimaryColor('#000000')
    ->setProductId(1)
    ->setReturnUrl('https://return-url.com')
    ->setSecondaryColor('#ffffff')
    ->setSlug('checkout-slug')
    ->setUrl('https://url.com');

$service->create($checkout);
```

## Update

The CheckoutService->update() method updates a Checkout model.

```php
use PlugAndPay\Sdk\Model\Checkout;
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\CheckoutService;

$client = new Client($token);
$service = new CheckoutService($client);

$checkout = $service->find($id);

$checkout->setName('New Name');

$service->update($checkout);
```

## Delete

The CheckoutService->delete() method deletes a Checkout model.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\CheckoutService;
  
$client = new Client($token);
$service = new CheckoutService($client);

$service->delete($id);
```