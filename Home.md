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

## Usage

### How to create a new tube provider

```php
namespace AppBundle\Tube;

use Everlution\TubeBundle\Provider\AbstractTubeProvider;
use Everlution\TubeBundle\Model\Interfaces\JobInterface;

class FirstTube extends AbstractTubeProvider
{
    private $predis;

    private $mailer;

    public function __construct(
        Pheanstalk $pheanstalk, 
        $queueName, 
        $eventDispatcher, 
        JobSerializerInterface $serializer,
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
        $payload = $job->getData();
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
app.tube.first:
    class: AppBundle\Tube\FirstTube
    arguments:
        - @everlution_tube.pheanstalk
        - 'first'
        - @event_dispatcher
        - @everlution_tube.serializer.job
        - @app.predis
        - @app.mailer
    calls:
        - [ setPriority, [ 1024 ] ]
        - [ setDelay, [ 0 ] ]
        - [ setTtr, [ 0 ] ]
        - [ setMaxRetriesOnFailure, [ 3 ] ]
        - [ setDelayOnRetry, [ 0 ] ]
```

### How to produce a new job

```php
$job = $this
    ->container
    ->get('everlution_tube.factory.job')
    ->create()
;
$job
    ->setPriority(1)
    ->setTtr(60)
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

### How to get info on a tube provider