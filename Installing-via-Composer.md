### You can install via [Composer](https://getcomposer.org)
Create composer.json like following
```
{
    "require": {
        "HiberniaCDN/api-client-php": "dev-master"
    },
    "repositories": [
        {
            "type": "vcs",
            "url": "git@github.com:HiberniaCDN/api-client-php.git"
        }
    ]
}
```
Run composer to install
```
$ php composer.phar install
```

Include autoloader in your script

``` php
# Include AutoLoader
include_once __DIR__ . '/vendor/autoload.php';
```