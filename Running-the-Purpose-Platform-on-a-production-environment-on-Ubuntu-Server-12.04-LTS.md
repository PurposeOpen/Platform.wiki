The configuration details provided here are to get Purpose Platform running on a production environment.
These steps where used to setup a production environment running on [Linode](http://www.linode.com/) with: 2 web servers, a load balancer and 1 database server.


## Database server installation

Despite the application has been developed using a database abstraction layer (ActiveRecord), it was only tested with MySql. In particular we are using MySql version 5.5. Below you find generic installation commands.

### Install MySQL

- `sudo apt-get update && sudo apt-get upgrade`  
- `sudo apt-get install mysql-server mysql-client`  

### Configure MySQL to be available for remote TCP connections
- Edit /etc/mysql/my.cnf and comment out the bind_address setting
- Execute the following queries:  
`GRANT ALL ON *.* to root@'%' IDENTIFIED BY '<root password>';`  
`FLUSH PRIVILEGES;`


### Solr
Solr is a search platform. It is build on Java and can be used in different ways: hosted on tomcat or any other java container or in can also be self-hosted.
It does not use any database, it manages all the information in an internal file structure.

When working with Ruby on Rails you can use a gem called _Sunspots_ that provides an nice abstraction layer that integrates smoothly with ActiveRecord API. Purpose platform uses Sunspot.
When you save your models, the information is stored in the database and Solr is notified so it can update its index.

When you search for your models, if you know to use Solr, then you have to add special code for it, if not, the search is performed with the ActiveRecord methods.

Sunspot allows you to run a self-host Solr instance (you don't need to install any java container), so it is totally transparent for the developer. This is fine for a development environment.

When running on a production environment, the self-hosted strategy is not recommended, so you should setup a Solr instance on Tomcat for example. 

To setup a Tomcat-based Solr instance you can follow these instructions: https://github.com/sunspot/sunspot/wiki/Configure-Solr-on-Ubuntu%2C-the-quickest-way
 
For Solr-Tomcat instance you will need to add a configuration file for Sunspot: _config/sunspot.yml_ to tell your application where Solr is located (when working on development this file is not need because default settings are used).

Our Linode server is running Solr version 1.4.1.


## Web server installation

Like any other Rails application, the platform can be run on different web servers. We have tested using Nginx and Passenger. Below you will find the detail step to configure your Ubuntu web server from scratch.

### Create user
- `adduser platform -m -s /bin/bash`  
- `passwd platform`  
- Log out and log in with platform user

### Install git
- `sudo apt-get install git`  

### Install RVM
- `sudo apt-get update`
- `sudo apt-get install build-essential`
- `curl -L https://get.rvm.io | bash -s stable --ruby`

### Clone Platform repository:
- `mkdir -p /var/www && git clone https://github.com/PurposeOpen/Platform.git -b vps /var/www/platform`

### Install libs and gems:
- `sudo apt-get install libmysql-ruby libmysqlclient-dev libcurl4-openssl-dev`
- `cd /var/www/platform && bundle install`

### Install Nginx & Passenger (for details on RVM integration see http://blog.phusion.nl/2010/09/21/phusion-passenger-running-multiple-ruby-versions/ and https://rvm.io/integration/passenger)
- `rvm use 1.9.3-p194`
- `gem install passenger --pre --version 3.9.2.beta`
- `rvmsudo passenger-install-nginx-module`
- `wget -O init-deb.sh http://library.linode.com/assets/660-init-deb.sh`
- `sudo mv init-deb.sh /etc/init.d/nginx`
- `sudo chmod +x /etc/init.d/nginx`
- `sudo /usr/sbin/update-rc.d -f nginx defaults`

### Deploy the application
- `sudo vim /opt/nginx/conf/nginx.conf`
- Update as follows:

        user platform;
        worker_processes  1;

        events {
            worker_connections  1024;
        }

        http {
            passenger_root /home/platform/.rvm/gems/ruby-1.9.3-p194/gems/passenger-3.9.2.beta;
            passenger_ruby /home/platform/.rvm/wrappers/ruby-1.9.3-p194/ruby;

            include       mime.types;
            default_type  application/octet-stream;

            log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                              '$status $body_bytes_sent "$http_referer" '
                              '"$http_user_agent" "$http_x_forwarded_for"';

            sendfile        on;

            keepalive_timeout  65;

            server {
                listen       80;
                server_name  vps.platform.purpose.com;

                access_log  /var/www/platform/log/access.log main;
                error_log /var/www/platform/log/production.log info;

                passenger_enabled on;
                rails_env production;

                root /var/www/platform/public;

                error_page   500 502 503 504  /50x.html;
                location = /50x.html {
                    root   html;
                }
            }

            # HTTPS server
            #
            server {
                listen       443;
                server_name  vps.platform.purpose.com;

                access_log  /var/www/platform/log/access.log main;
                error_log /var/www/platform/log/production.log info;

                ssl                  on;
                ssl_certificate      /var/www/platform/certs/cacert.pem;
                ssl_certificate_key  /var/www/platform/certs/server.key;

                passenger_enabled on;
                rails_env production;

                root /var/www/platform/public;
            }
        }

### To serve assets from server
- `bundle exec rake assets:precompile`
- Update config/environments/production.rb to: config.serve_static_assets = true


### Cron jobs

- `crontab -e`
- Add the following entries:  
`@reboot /var/www/platform/cron_runner.sh "clockwork lib/tasks/clock.rb" "/var/www/platform/log/clock.log"`  
`@reboot QUEUE=default /var/www/platform/cron_runner.sh "rake jobs:work" "/var/www/platform/log/worker.log"`  
`@reboot QUEUE=list_cutter_blaster /var/www/platform/cron_runner.sh "rake jobs:work" "/var/www/platform/log/list_cutter_blaster.log"`


## Optional components installation

### Memcached
- Install:  
`sudo apt-get install memcached`  
- Allow remote connections:  
`sudo vim /etc/memcached.conf`
- Update -l 127.0.0.1 to -l 0.0.0.0
- Allow incoming connections through firewall:  
`sudo iptables -A INPUT -p tcp --dport 11211 -j ACCEPT`
- Restart memcached:  
`sudo /etc/init.d/memcached restart`
