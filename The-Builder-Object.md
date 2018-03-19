If you wish to customise which HTTP client the SDK is using, you can pass an instance of `NathanDunn\Chargebee\HttpClient\Builder` as the third parameter of `NathanDunn\Chargebee\Client`.

The first required parameter is the authorisation key from Chargebee. This will be used when making requests to the Chargebee API.

The second parameter is the HTTP Client. If no parameter is supplied, HTTPlug will try to find a client using [HTTP Client Discovery](http://docs.php-http.org/en/latest/discovery.html#http-client-discovery).

The third parameter passed should be an instance of [Request Factory](http://docs.php-http.org/en/latest/message/message-factory.html). If no parameter is supplied, HTTPlug will try to find a client using [Message Factory Discovery](http://docs.php-http.org/en/latest/discovery.html#psr-7-message-factory-discovery).