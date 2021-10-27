## Basic
When creating an order, you can load the same extra information as in [Show Orders](#Include Order extra informationhips).

```php
use \PlugAndPay\Sdk\Entity\Address;
use \PlugAndPay\Sdk\Entity\Billing;
use \PlugAndPay\Sdk\Entity\Comment;
use \PlugAndPay\Sdk\Entity\Item;
use \PlugAndPay\Sdk\Entity\Money;
use \PlugAndPay\Sdk\Entity\Order;
use \PlugAndPay\Sdk\Entity\Payment;
use \PlugAndPay\Sdk\Enum\OrderIncludes;
use \PlugAndPay\Sdk\Enum\PaymentStatus;
use \PlugAndPay\Sdk\Enum\TaxExempt;
use \PlugAndPay\Sdk\Service\Client;
use \PlugAndPay\Sdk\Service\StoreOrderService;

$client  = new Client($refeshToken);
$service = new StoreOrderService($client);
$order = (new Order())
    ->taxExempt(TaxExempt::REVERSE)
    ->setTaxIncluded(true)
    ->setHidden(false)
    ->setBilling(
        (new Billing())
            ->setAddress(
                (new Address(...))
                    ->setCity(...)
                    ->setCountry(...)
                    ->setStreet(...)
                    ->setStreetSuffix(...)
                    ->setZipcode(...)
            )
            ->setCompany(...)
            ->setEmail('rosalie39@example.net')
            ->setFirstName('Bilal')
            ->setInvoiceEmail(...)
            ->setLastName('de Wit')
            ->setTelephone(...)
            ->setWebsite(...)
    )
    ->setComments([
        (new Comment())->setValue('the comment'),
    ])
    ->setItems([
        (new Item())
            ->setAmount(new Money(10.))
            ->setLabel('the-label')
            ->setQuantity(2)
            ->setTaxByRateId(123)
            ->setProductId(123),
    ])
    ->setPayment((new Payment())->setStatus(PaymentStatus::PROCESSING))
    ->setTags(['first_tag', 'second_tag']);

$order = $service->create($order);
$orderId = $order->id();
```
