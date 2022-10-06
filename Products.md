## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Index

The ProductService->get() method extracts all Product models.

The ProductService->include() method extracts model relation values.

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\ProductService;

$client = new Client($token);
$service = new ProductService($client);

$products = $service->include(
    ProductIncludes::PRICING,
    ProductIncludes::TAX_RATES,
)->get();
```

## Show

The ProductService->find() method extracts one Product models.

The ProductService->include() method extracts model relation values.

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\ProductService;

$client = new Client($token);
$service = new ProductService($client);

$product = $service->include(
    ProductIncludes::PRICING,
    ProductIncludes::TAX_RATES,
)->find(1);
```

## Store

The ProductService->create() method stores one Product model to the Plug and Pay dashboard.

The ProductService->include() method extracts model relation values.

```php
$client = new Client($token);
$service = new ProductService($client);

$stock = (new Stock())
    ->setEnabled(true)
    ->setHidden(false)
    ->setValue(420);

$taxRate = (new TaxRate())
    ->setId(56);

$pricingTax = (new PricingTax())
    ->setRate($taxRate);

$shipping = (new Shipping())
    ->setAmount(100.00);

$tierOne = (new PriceTier())
    ->setAmount(100.00)
    ->setQuantity(10);

$tierTwo = (new PriceTier())
    ->setAmount(10.00)
    ->setQuantity(100);

$priceRegular = (new PriceRegular())
    ->setAmount(400.00);

$priceFirst = (new PriceFirst())
    ->setAmount(100.00);

$priceOne = (new Price())
    ->setFirst($priceFirst)
    ->setRegular($priceRegular)
    ->setInterval(Interval::QUARTERLY)
    ->setSuggested(true)
    ->setTiers([$tierOne, $tierTwo]);

$priceTwo = (new Price())
    ->setFirst($priceFirst)
    ->setRegular($priceRegular)
    ->setInterval(Interval::MONTHLY)
    ->setSuggested(true)
    ->setTiers([$tierOne, $tierTwo]);

$productPricing = (new ProductPricing())
    ->setTaxIncluded(true)
    ->setPrices([$priceOne, $priceTwo])
    ->setShipping($shipping)
    ->setTax($pricingTax);

$product = (new Product)
    ->setDescription('lorem ipsum')
    ->setLedger(99998)
    ->setPhysical(true)
    ->setPricing($productPricing)
    ->setPublicTitle('Lorem Ipsum')
    ->setSku('123-sku-sub')
    ->setSlug('lorem-ipsum')
    ->setStock($stock)
    ->setTitle('Lorem Ipsum')
    ->setType(ContractType::SUBSCRIPTION);

$product = $service->include(
    ProductIncludes::PRICING,
    ProductIncludes::TAX_RATES,
)->create($product);
```

## Index

To load more information see [Extra Information](#extra-information).

```php
use \PlugAndPay\Sdk\Enum\ProductIncludes;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\ProductService;

$client  = new Client($token);
$service = new ProductService($client);

$products = $service->include(ProductIncludes::PRICING, ProductIncludes::SHIPPING)->get();
```

### Filter

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\ProductService;
use \PlugAndPay\Sdk\Filters\ProductFilter;

$client  = new Client($token);
$service = new ProductService($client);

$products = $service->get(function(ProductFilter $filter) {
    $filter
      ->direction(\PlugAndPay\Sdk\Enum\Direction::ASC)
      ->hasLimitedStock(1)
      ->isDeleted(1)
      ->limit(10)
      ->page(1)
      ->q('Lorem')
      ->sort(\PlugAndPay\Sdk\Enum\ProductSortType::ACTIVE_SUBSCRIPTIONS)
      ->tag(['blauw', 'boek'])
      ->type(\PlugAndPay\Sdk\Enum\ProductSortType::SUBSCRIPTION);
});
```

## Update product

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\ProductService;
use PlugAndPay\Sdk\Entity\Product;
use PlugAndPay\Sdk\Exception\DecodeResponseException;

$client  = new Client($token);
$service = new ProductService($client);
$productId = 12;

try {
    $service->update(
        productId,
        fn(Product $product) => $product
            ->setStock((new Stock())
                ->setHidden(true)
                ->setEnabled(true)
                ->setValue(100)
            )
    );
} catch (DecodeResponseException $e) {
    // Do your exception handling
}
```

## Destroy product

```php
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\ProductService;

$client  = new Client($token);
$service = new ProductService($client);

$productId = 12;

$service->delete($productId);
```

## Extra Information

By using the include method you can get more information. It is important that you only request the information you
need.

```php
use \PlugAndPay\Sdk\Enum\ProductIncludes;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\ProductService;

$client  = new Client($token);
$service = new ProductService($client);

$service
    ->include(
        ProductIncludes::PRICING,
        ProductIncludes::SHIPPING,
    )
    ->find(1);
```