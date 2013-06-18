At [Foodcoop Amsterdam](http://www.foodcoop.nl/) we have some differences with the way things happen at the German sites using this software. This page is here to describe them, and track progress. There is another page for [[Deployment]] notes.

The version of foodsoft we're running is at [foodcoop-adam](https://github.com/foodcoops-adam/foodsoft/tree/foodcoop-adam). Changes we have with respect to [master](https://github.com/foodcoops/foodsoft/master) (at the time of writing):
* Public signup (branch [selfsignup](https://github.com/foodcoop-adam/foodsoft/tree/selfsignup))
* Online payments (branch [onlinepay](https://github.com/foodcoop-adam/foodsoft/tree/onlinepay))
* Import from different file formats (branch [multiimport](https://github.com/foodcoop-adam/foodsoft/tree/multiimport))
* Rigorous user-interface changes (branch [uicleanup](https://github.com/foodcoop-adam/foodsoft/tree/uicleanup))
* Some other small changes - these changes MUST be documented here!
  * [5874a60](https://github.com/foodcoop-adam/foodsoft/commit/5874a60134fb3f91d26ae686153d1a65d252fbeb) include mollie iDEAL configuration for foodcoop
  * The file [config/app_config.yml](https://github.com/foodcoop-adam/foodsoft/blob/foodcoop-adam/config/app_config.yml)
  * The file [README.md](https://github.com/foodcoop-adam/foodsoft/blob/foodcoop-adam/README.md)

Please see [this document](https://docs.google.com/document/d/1RgnEOz-bds1fnwPOMhRbYHmwu62kZmQ2AJwppavBw8g/pub) as well.