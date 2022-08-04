# Installation

MonkeyPod's PHP SDK should be installed using composer:

```composer require monkeypod/api```

# Setup and Configuration

The two pieces of data you'll need are:
1. Your API Key
2. The subdomain where your organization accesses MonkeyPod
(e.g., "goodwork" for "goodwork.monkeypod.io")

Static configuration is the best choice for most use cases. You can run your setup and configuration code somewhere in your application's boot process. This creates a global API Client object that will automatically be used for all API calls.

```php
use MonkeyPod\Api\Client;

$apiKey = "your-api-key-from-monkeypod";
$subdomain = "my-organization-subdomain";

Client::configure($apiKey, $subdomain);
```

Alternatively, dynamic configuration can be used to scope the configuration to a specific resource. This may be useful in testing or if there's some reason why you would need to use different API keys for different resources. 

```php
use MonkeyPod\Api\Client;

$apiKey = "your-api-key-from-monkeypod";
$subdomain = "my-organization-subdomain";

$client = new Client();
$client->setApiKey($apiKey);
$client->setSubdomain($subdomain);

// If you use this approach, you'll need to pass the client in
// the constructor of any resources.

$entity = new \MonkeyPod\Api\Resources\Entity($client);
```