If you received a notification "**There is no extension able to load the configuration for**" when resetting the cache, check the bundle.php file: it may well be that for some reason the bundle did not register there.

In this case, you need to either deal with the cause of this case or manually register the bundle.

If you chose the second option, just add this line to the end of the **bundle.php** file:
```php
Reiterus\McxInfoBundle\McxInfoBundle::class => ['all' => true]
```