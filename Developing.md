**Note** This page is outdated, we're using `capistrano` for deployment now.

***

The server `order.foodcoop.nl` is setup as explained in [[Deployment]], using [Passenger](https://www.phusionpassenger.com/download/#open_source) and [Apache](http://httpd.apache.org/) on [CentOS 6](http://www.centos.org/). Applications run as user `foodsoft`. There are three instances used by all:
* production - [`/foodsoft`](https://order.foodcoop.nl/foodsoft/f) - code `~foodsoft/foodsoft` - Apache `/etc/httpd/conf.d/foodsoft.conf` - production db
* beta - [`/foodsoft-beta`](https://order.foodcoop.nl/foodsoft-beta/f) - code `~foodsoft/beta` - Apache `/etc/httpd/conf.d/foodsoft-beta.conf` - production db
* test - [`/foodsoft-test`](https://order.foodcoop.nl/foodsoft-test/f) - code `~foodsoft/test` - Apache `/etc/httpd/conf.d/foodsoft-test.conf` - test db
* and [phpMyAdmin](https://order.foodcoop.nl/phpMyAdmin) for direct database access (you need a personal login)

Be careful when using the production database!

Beta is set to not cache resources, so it is an option to try out some changes. Please note that we might want supply this url to some members to test new functionality. For now, feel free. To visit the beta instance, use `/foodsoft-beta/f/` as the url path (forgetting `/f` redirects to a wrong location).

Some developers do not have Ruby on Rails running on their computer, I suggest that they start their own copy on the foodcoop server running as their own user on a local port and use ssh-forwarding to connect. Please do not use the production database, or only very carefully when you really need to.

## Branches
We work on several branches.
* `master` - Foodcoop Amsterdam's branch = merge of feature branches + some small extra patches. We try to keep this stable.
* `multiimport` - feature branch with improvements in the product import functionality
* `selfsignup` - feature branch allowing users to signup from the web
* `uicleanup` - feature branch with user-interface cleanup for foodcoop-adam (see issue [#10](https://github.com/wvengen/foodsoft/issues/10))

See also [[Foodcoop adaptations]].

When you want to work on a more substantial feature (more than one or two commits), please create a feature branch yourself. This will make it possible later to contribute back to upstream.

## Updating production
Production **must** run the foodcoop-adam branch. Only run code that you have tested - preferably on the beta instance too.
```sh
[foodsoft@order ~]$ cd foodsoft
[foodsoft@order foodsoft]$ git pull
[foodsoft@order foodsoft]$ rake assets:precompile
[foodsoft@order foodsoft]$ touch tmp/restart.txt
```
If the database definition was changed, you need to run database migrations after pulling:
```sh
[foodsoft@order foodsoft]$ rake db:migrate RAILS_ENV=production
```

TODO - make both production and beta git repositories on the production server to deploy using git