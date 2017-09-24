# Create Transaction

Create a transaction to start the payment request process with the product/service, value, quantity, etc.

This transaction will initially have the status of `new`. This transaction will only have its status changed when the integrator sets its form of payment.

After you create the charge, `charge_id` will be returned, which is the unique identifier of the transaction and will be used to associate with the form of payment, also known as` transactionReferenceCode`. 

To retrieve the transaction reference code we used the `getTransactionReferenceCode()` method of object response.

## Method

- authorize

Returns: Omnipay\Gerencianet\Message\Response

## Params

Optional list of items

- Item
    - name
    - quantity
    - price

## Example

```php
$gateway = Omnipay::create("Gerencianet");
$gateway->initialize(array(
    'clientId' => '{YOUR-CLIENT-ID}',
    'secret' => '{YOUR-SECRET}',
    'testMode' => true
));

$options = array(
    'items' => array(
        array(
            'name' => 'Item 1',
            'quantity' => 1,
            'price' => 10
        ),
        array(
            'name' => 'Item 2',
            'quantity' => 2,
            'price' => 20
        ),
    ),
);

$response = $gateway->authorize($options)->send();
$charge_id = $response->getTransactionReference();
```