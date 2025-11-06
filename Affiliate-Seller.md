## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Index Affiliate Seller

The `new AffiliateSellerService($client)->get()` method can extract all Affiliate Seller models. The `new AffiliateSellerService($client)->find(123)` method can extract one specific Affiliate Seller model. With the `new AffiliateSellerService($client)->include()` method you can extract model relation values.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client = new Client($token);
$service = new AffiliateSellerService($client);

$sellers = $service->include(
    AffiliateSellerIncludes::ADDRESS,
    AffiliateSellerIncludes::CONTACT,
    AffiliateSellerIncludes::PROFILE,
    AffiliateSellerIncludes::STATISTICS,
    AffiliateSellerIncludes::PAYOUT_OPTIONS,
    AffiliateSellerIncludes::PAYOUT_METHODS,
)->get();
```

### Filters

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Filters\AffiliateSellerFilter;
use PlugAndPay\Sdk\Enum\Direction;
use PlugAndPay\Sdk\Enum\SellerSortType;
use PlugAndPay\Sdk\Enum\SellerStatus;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellers = $service->get(
    (new AffiliateSellerFilter())
        ->direction(Direction::DESC)
        ->eligibleForPayout(true)
        ->limit(10)
        ->query('search term')
        ->since(new DateTimeImmutable('2024-01-01'))
        ->sort(SellerSortType::COMMISSION)
        ->status(SellerStatus::ACCEPTED)
        ->until(new DateTimeImmutable('2024-12-31'))
);
```

## Show Affiliate Seller

The AffiliateSellerService->find() method can extract a single Affiliate Seller model.

The AffiliateSellerService->include() method extracts model relation values.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::ADDRESS,
    AffiliateSellerIncludes::CONTACT,
    AffiliateSellerIncludes::PROFILE,
    AffiliateSellerIncludes::STATISTICS,
    AffiliateSellerIncludes::PAYOUT_OPTIONS,
    AffiliateSellerIncludes::PAYOUT_METHODS,
)->find($sellerId);

$id            = $seller->id();
$name          = $seller->name();
$email         = $seller->email();
$profileId     = $seller->profileId();
$status        = $seller->status()->value;
$declineReason = $seller->declineReason();
$payoutMethods = $seller->payoutMethods();
```

## Extra Information

By using the include method you can get more information. It is important that you only request the information you need.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$service->include(
    AffiliateSellerIncludes::ADDRESS,
    AffiliateSellerIncludes::CONTACT,
    AffiliateSellerIncludes::PROFILE,
    AffiliateSellerIncludes::STATISTICS,
    AffiliateSellerIncludes::PAYOUT_OPTIONS,
    AffiliateSellerIncludes::PAYOUT_METHODS,
)->find($sellerId);
```

### Address

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::ADDRESS
)->find($sellerId);

$address = $seller->address();

$city        = $address->city();
$country     = $address->country()->value;
$street      = $address->street();
$houseNumber = $address->houseNumber();
$zipcode     = $address->zipcode();
```

### Contact

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::CONTACT
)->find($sellerId);

$contact = $seller->contact();

$company    = $contact->company();
$email      = $contact->email();
$firstName  = $contact->firstName();
$lastName   = $contact->lastName();
$telephone  = $contact->telephone();
$website    = $contact->website();
```

### Profile

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::PROFILE
)->find($sellerId);

$profile = $seller->profile();

$profileId = $profile->id();
```

### Statistics

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::STATISTICS
)->find($sellerId);

$statistics = $seller->statistics();
```

### Payout Options

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::PAYOUT_OPTIONS
)->find($sellerId);

$payoutOptions = $seller->payoutOptions();
```

### Payout Methods

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\AffiliateSellerService;
use PlugAndPay\Sdk\Enum\AffiliateSellerIncludes;

$client  = new Client($token);
$service = new AffiliateSellerService($client);

$sellerId = 1;
$seller = $service->include(
    AffiliateSellerIncludes::PAYOUT_METHODS
)->find($sellerId);

$payoutMethods = $seller->payoutMethods();

foreach ($payoutMethods as $payoutMethod) {
    $id        = $payoutMethod->id();
    $method    = $payoutMethod->method();
    $settings  = $payoutMethod->settings();
    $createdAt = $payoutMethod->createdAt();
    $updatedAt = $payoutMethod->updatedAt();
}
```