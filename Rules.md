## Introduction

For how to handle the exceptions correctly, see [Exceptions](https://github.com/plug-and-pay/sdk-php/wiki#exceptions).

## Index

The RuleService->get() method extracts all Rule models.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\RuleService;

$client = new Client($token);
$service = new RuleService($client);

$rules = $service->get();
```

## Filters

The RuleService->get() method accepts a RuleFilter to narrow the result set.

```php
use PlugAndPay\Sdk\Enum\RuleGroupType;
use PlugAndPay\Sdk\Filters\RuleFilter;
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\RuleService;

$client = new Client($token);
$service = new RuleService($client);

$rules = $service->get(
    (new RuleFilter())
        ->actionType(['add_huddle_levels', 'remove_huddle_levels'])
        ->checkoutId(1)
        ->driver('huddle')
        ->formId(1)
        ->group(RuleGroupType::PRODUCT)
        ->productId(1)
        ->upsellId(1)
);
```

The actionType() filter takes one or more action types and returns the rules performing any of them, so the add
and remove rules of one integration come back in a single call.

## Show

The RuleService->find() method extracts one Rule model.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\RuleService;

$client = new Client($token);
$service = new RuleService($client);

$rule = $service->find($id);
```

## Store

The RuleService->create() method creates a new Rule model.

```php
use PlugAndPay\Sdk\Model\Rule;
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\RuleService;

$client = new Client($token);
$service = new RuleService($client);

$rule = (new Rule())
    ->setActionType('call_webhook')
    ->setActionData(['url' => 'https://example.com/webhook'])
    ->setTriggerType('order_paid')
    ->setConditionData(['product_id' => [1]])
    ->setName('Plug&Pay Example Rule')
    ->setDriver('webhook')

$rule = $service->create($rule);
```

## Update

The RuleService->update() method updates a Rule model.

```php
use PlugAndPay\Sdk\Model\Rule;
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\RuleService;

$client = new Client($token);
$service = new RuleService($client);

$id = 1;
$rule = $service->find($id);

$rule->setName('New Name');

$rule = $service->update($rule);
```

## Delete

The RuleService->delete() method deletes a Rule model.

```php
use PlugAndPay\Sdk\Service\Client;
use PlugAndPay\Sdk\Service\RuleService;
  
$client = new Client($token);
$service = new RuleService($client);

$id = 1;
$service->delete($id);
```