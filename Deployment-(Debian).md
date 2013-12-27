We're using a Debian virtual machine at greenhost.nl to host foodsoft instances. This page is a log of things there were needed to get a deployed website. There's also a page on [deployment on CentOS](Deployment-%28CentOS%29)

# General system setup

* Creation of users, public-key ssh access (disabled ssh password authentication)
* Set hostname

# Ruby setup

* Multi-user [RVM](http://rvm.io/rvm/install) install need to run as _normal user_ using `sudo`
    ```sh
    sudo apt-get install curl bzip2 git-core subversion build-essential
    \curl -sSL https://get.rvm.io | sudo bash -s stable
    ```
* Disable installation of documentation, add to `/etc/gemrc` (from [here](http://wiki.phys.ethz.ch/readme/install_rvm_ruby_and_rails)):
    ```
    gem: --no-rdoc --no-ri
    ```

* Install Ruby: `rvm install 1.9.3`, this will install it for all users.

# Apache setup

* `apt-get install apache2-mpm-worker`
* [install Passenger](http://www.modrails.com/documentation/Users%20guide%20Apache.html#install_on_debian_ubuntu) from its apt repository
    ```sh
    apt-get install apt-transport-https
    echo "deb https://oss-binaries.phusionpassenger.com/apt/passenger wheezy main" >>/etc/apt/sources.list
    apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7
    apt-get install apache2-mpm-worker libapache2-mod-passenger
    ```
* Disable cgi-bin (comment lines) in `/etc/apache2/sites-available/default` and `default-ssl`
* set `ServerName`, set `ServerAdmin` in `/etc/apache2/sites-available/default` (globally, outside `VirtualHost`)
* Setup SSL
  * Get certificate, e.g. from [gogetssl](http://www.gogetssl.com/domain-validation/comodo-positive-ssl/) (PositiveSSL), save key and file e.g. in `/etc/ssl/private`. Check permissions!
  * `a2enmod ssl && a2ensite default-ssl`
  * Store chain in separate file, in reverse order, without certificate (explained [here](https://support.comodo.com/index.php?_m=knowledgebase&_a=viewarticle&kbarticleid=1209))
  * Set `SSLCertificateFile`, `SSLCertificateKeyFile` and `SSLCertificateChainFile` (in `/etc/sites-enabled/default-ssl`)
  * check configuration at [SSL Labs](https://www.ssllabs.com/ssltest/) (or at [gogetssl](https://www.gogetssl.com/check-ssl-installation/))
  * redirect all to https in http config: `Redirect permanent / https://order.foodcoop.nl/`
* Setup administration area in `/etc/apache2/sites-available/default-ssl`
      ```
      ## Administration tools
      <Location /admin>
         AllowOverride None
         AuthType Basic
         AuthName "Admin Tools"
         AuthUserFile "/etc/apache2/adminusers.htpasswd"
         Require valid-user
      </Location>
      <Location /admin/server-status>
         SetHandler server-status
      </Location>
      ```

  * Tweak server-status in `/etc/apache2/mods-enabled/status.conf` (disable default!)
* 

TODO
* Apache config
* MySQL
* foodsoft
* firewall
