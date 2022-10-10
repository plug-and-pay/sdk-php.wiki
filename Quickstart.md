## Introduction

### Creating a token

We need a token to be able to connect to the Plug&Pay dashboard. To create a token navigate to the admin dashboard of
Plug&Pay.

* Click on "Settings" in the sidebar.
* Click on "Developers" In the tab "Integrations".
* Sign the "Developer Agreement".
* Click on "Add new API key"
* Enter a name for your API key

### Products

#### Plug&Pay Dashboard Connection

Connect to the dashboard with our Client.

```php
use PlugAndPay\Sdk\Service\Client;

$client = new Client('your_access_token');
```

#### Get all products

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\ProductService;

$client = new Client('your_access_token');
$productService = new ProductService($client);

$products = $productService->get();
```

#### Get one product

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\ProductService;

$client         = new Client('your_access_token');
$productService = new ProductService($client);

$productId = 1;
$product   = $productService->find($productId);
```

#### Store Product

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\ProductService;
use PlugAndPay\Sdk\Entity\Product;

$client         = new Client('your_access_token');
$productService = new ProductService($client);

$product = (new Product())
    ->setTitle('Product Title')
    ->setPhysical(false);

$product = $productService->create($product);

$productId = $product->id();
```

#### Update Product

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\ProductService;
use PlugAndPay\Sdk\Entity\Product;

$client         = new Client('your_access_token');
$productService = new ProductService($client);

$productId = 1;
$productService->update(
    $productId,
    fn(Product $product) => $product->setTitle('Updated Product Title')
);
```

### Orders

### Subscriptions
