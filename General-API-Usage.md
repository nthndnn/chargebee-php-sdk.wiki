## Creating a new instance
You can create an instance of the Chargebee client by passing the site ID and key as the first and second parameters into the constructor of the `\NathanDunn\Chargebee\Client` class. If you wish to customise your client instance, you can optionally pass a [Builder object](https://github.com/nathanjdunn/chargebee-php-sdk/wiki/The-Builder-Object) as a third parameter.

```php
$client = new \NathanDunn\Chargebee\Client('test', 'test_jr2sgprosh2diurghjd');
```

Endpoints are organised by resources. In order to list all subscriptions, you can do the following:

```
$sub = $client->subscription()->list();
```

