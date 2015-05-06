## Installation

In `composer.json`:

```
"require": {
    "everlution/tube-bundle": "dev-master"
},
"repositories" : [
        {
            "type" : "vcs",
            "url" : "https://github.com/everlution/tube-bundle.git"
        }
    ],
```

In `app/AppKernel.php`:

```php
public function registerBundles()
{
    $bundles = array(
        ...
        new Everlution\TubeBundle\EverlutionTubeBundle(),
        ...
    );
}
```

In `app/config/config.yml`:

```yml
everlution_tube:
    beanstalkd:
        host: 127.0.0.1
        port: 11300
    job_class: Everlution\TubeBundle\Model\Job # this is the default value
```