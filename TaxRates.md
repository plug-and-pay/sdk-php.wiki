## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Index

The TaxRateService->get() method can extract all TaxRate models.

The TaxRateService->include() method extracts model relation values.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\TaxRateService;
use PlugAndPay\Sdk\Enum\TaxRateIncludes;

$client = new Client($token);
$service = new TaxRateService($client);

$taxRates = $service->include(
    TaxRateIncludes::COUNTRY,
)->get();
```
