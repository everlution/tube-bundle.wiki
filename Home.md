## Info

The bundle provides an interface for adding new adapters.

At the moment you can find the pheanstalk adapter (using Beanstalkd).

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

The configuration is completely optional, in `app/config/config.yml`:

```yml
everlution_tube:
    job_class: Everlution\TubeBundle\Model\Job # OPTIONAL: this is the default value
```

## Usage

### How to create a new tube provider

```php
namespace AppBundle\Tube;

use Everlution\TubeBundle\Provider\AbstractTubeProvider;
use Everlution\TubeBundle\Model\Interfaces\JobInterface;

use Everlution\TubeBundle\Adapter\AdapterInterface;

class FirstTube extends AbstractTubeProvider
{
    private $predis;

    private $mailer;

    public function __construct(
        AdapterInterface $adapter, 
        $tubeName, 
        $eventDispatcher, 
        $predis,
        $mailer
    ) {
        parent::__construct($pheanstalk, $queueName, $eventDispatcher, $serializer);
        $this->predis = $predis;
        $this->mailer = $mailer;
    }

    public function consumeOne(JobInterface $job)
    {
        // Here the logic for consuming the job
        // The job's life cycle is managed by the parent class
        $payload = $job->getPayload();

        if (!filter_var($payload['email'], FILTER_VALIDATE_EMAIL) === false) {
            throw new MyCustomException('Invalid email address');
        }

        $this
            ->mailer
            ->setFrom('whatever@whatever.com')
            ->addTo($payload['email'])
            ->setSubject('The subject')
            ->setBody('The body')
            ->send()
        ;
    }

    public function validateJob(JobInterface $job)
    {
        $payload = $job->getPayload();

        if (empty($payload['email'])) {
            throw new InvalidJobException($job);
        }
    }

    public function isStopped()
    {
        $status = $this
            ->predis
            ->get('everlution_tube:' . $this->getTubeName())
        ;
        return $status == 'STOPPED';
    }

    public function start()
    {
        $this
            ->predis
            ->set('everlution_tube:' . $this->getTubeName(), 'STARTED')
        ;
    }

    public function stop()
    {
        $this
            ->predis
            ->set('everlution_tube:' . $this->getTubeName(), 'STOPPED')
        ;
    }

}

```

Register the provider

```yml
services:
    app.pheanstalk:
        class: Pheanstalk\Pheanstalk
        arguments:
            - 127.0.0.1
            - 11300
    app.tube.adapter.pheanstalk:
        class: Everlution\TubeBundle\Adapter\PheanstalkAdapter
        arguments:
            - @everlution_tube.serializer.job
            - @app.pheanstalk
    app.tube.first:
        class: AppBundle\Tube\FirstTube
        arguments:
            - @app.tube.adapter.pheanstalk
            - 'first'
            - @event_dispatcher
        calls:
            - [ setPriority, [ 1024 ] ]
            - [ setDelay, [ 0 ] ]
            - [ setTtr, [ 0 ] ]
            - [ setMaxRetriesOnFailure, [ 3 ] ]
            - [ setDelayOnRetry, [ 0 ] ]
        tags:
            - { name: everlution_tube.provider }
```

### How to produce a new job

```php
$job = $this
    ->container
    ->get('everlution_tube.factory.job')
    ->create()
;
$job
    ->setPriority(1) // this will override the priority defined in the tube provider
    ->setTtr(60) // same as above
    ->setPayload(array(
        'age'  => rand(18, 50),
        'year' => rand(2015, 2030),
    ))
;

$tubeProvider = $this
    ->getContainer()
    ->get('app.tube.first')
;

$tubeProvider->produce($job);
```

### How to run the tube provider

```bash
app/console everlution_tube:run [--ttr[="..."]] [--extra[="..."]] [--jobs[="..."]] [tube-provider]
```

The script will keep terminating if the tube has been stopped.

### How to start a tube

```bash
app/console everlution_tube:start [tube-provider]
```

### How to stop a tube

```bash
app/console everlution_tube:stop [tube-provider]
```

### How to get info on a tube provider

```bash
app/console everlution_tube:info
```