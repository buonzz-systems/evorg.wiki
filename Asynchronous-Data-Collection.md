In order to avoid the possibility of having a slow response time of your app due to a large number of events being recorded during page load. The data collection mechanism is written in a way that its meant to be run in a background process. The process of saving the events is in the form of [Laravel Queues](https://laravel.com/docs/5.3/queues#introduction). It is **HIGHLY** recommended to use a different queue driver other than **sync**.

## Beanstalkd
For example, its very easy to setup a beanstalkd instance to your machine. see [How to install and use a beanstalkd](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-beanstalkd-work-queue-on-a-vps)
Though feel free to use any queue driver for Laravel. This will demonstrate beanstalkd for demo purposes.

Once installed, simply require the driver to your Laravel application

```
pda/pheanstalk ~3.0
```

you can now edit your .env file to use the beanstalkd driver

```
QUEUE_DRIVER=beanstalkd
```
you also need to check the **config/queue.php** file to customize other settings. 
For the **queue** parameter, ensure it is the same value as it is on the **app_id** in the **config/evorg.php file** to avoid two applications using the same queue name.

## Supervisord

In order for the queue workers to actually pick up the jobs from the queue, you can use supervisord to run the queue worker. Install it first using this [guide](http://supervisord.org/installing.html)

Once installed, you should create a new config file for supervisord called

```
/etc/supervisor/conf.d/yourappid.conf
```

replace **yourappid** with the actual app_id of your application.
Then inside the config file, put the following:

```
[program:yourappid]
command=/path/to/php artisan queue:work --daemon --queue=yourappid --tries=3
directory=/path/to/your/laravelapp/
stdout_logfile=/path/to/your/laravelapp/storage/logs/supervisord.log
redirect_stderr=true
autorestart=true
process_name=%(program_name)s_%(process_num)02d
numprocs=4
```

make sure to replace the following with actual values in your production server

* yourappid
* /path/to/php
* /path/to/your/laravelapp/

restart supervisord to apply your changes
