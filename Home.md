### Setting Up Environment
* Install ruby 1.9

  `apt-get install ruby1.9`
* Install gem bundler

  `gem install bundler`
* Install redis server 

  `apt-get install redis-server`
* Install postgresql database server

  `apt-get install postgresql postgresql-server-dev-all`


### Get the code
* Clone rubygems.org server code

 `git clone git://github.com/square/rubygems.org`

* Clone rubygems client code inside same directory as server code

 `git clone git://github.com/square/rubygems`

* Move to rubygems.org directory (server code)

 `cd rubygems.org`

* Install dependencies (this might give some errors, resolve dependencies manually)
 
 `bundle install`

### Setup database
 Run setup script 

`script/setup`
 
 Edit database configuration

 `sudo vim /config/database.yml`
 
 Comment out line 4 
 
 `host: localhost`
 
 Add following line in development section 

 `username: postgres`