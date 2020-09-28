Let's first retrieve an instance of PocketVault

```php
$vault = PocketVault::getInstance();
```

We can make that better by instead doing something like this:

```php
public function getPocketVault() : PocketVault {
   return PocketVault::getInstance()
}
```
You can place the above method anywhere you'd like, I recommend you place it on your plugin main class.

Checking if an Economy provider exists:
```php
if($this->getPocketVault()->getProviderManager()->hasProvider(ProviderName::ECONOMY)) {
   $this->getLogger()->info("Yay! there's an economy provider!"):
} else {
   $this->getLogger()->error("Ouch man! Does not have an economy provider");
}
```

The `ProviderName` is included in the `PocketVault` namespace, it's best to import the `PocketVault.phar` so you can get hints in your IDE. i.e; PHPStorm

Now head over to next page to see how you can get started creating your own custom Economy provider!