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
 
 Edit database configuration in server code

 `sudo vim /config/database.yml`
 
 Comment out line 4 
 
 `host: localhost`
 
 Add following line in development section 

 `username: postgres`

 Edit postgres configuration file
 
 `sudo vim /etc/postgresql/9.3/main/pg_hba.conf`

 Replace all occurrences of peer to trust

 `local   all             postgres                                trust`

 `local   all             all                                     trust`

 Restart postgres server

 `sudo /etc/init.d/postgresql restart`

 Run database rake task

 `bundle exec rake db:create:all db:drop:all db:setup db:test:prepare --trace`

### Run redis server and test the configurations so far

 `redis-server`
 
 `bundle exec rake`

### Importing gems into postgres database
 
 `bundle exec rake gemcutter:import:process vendor/cache`

### Run rubygems.org server
 move to rubygems.org directory and run the following command
 
 `rails server`

 Check if server is running successfully by navigating to [http://localhost:3000](http://localhost:3000)

### TUF Bootstrap
 Navigate to rubygems.org (server code)
 
 `export PATH=$PATH:script/tuf`

 Add this path to sudoers list also 
 
 `sudo vim /etc/sudoers`

 Copy key.rb and serialize.rb into rubygems.org/app/models/tuf from client code(rubygems)

 `sudo cp rubygems/lib/rubygems/tuf/key.rb rubygems.org/app/models/tuf`

 `sudo cp rubygems/lib/rubygems/tuf/serialize.rb rubygems.org/app/models/tuf`

 Edit rubygems.org/app/models/tuf/key.rb and rubygems.org/app/models/tuf/serialize.rb file

 replace `module Gem::TUF` with `module Tuf`

 Add following line in beginning of file rubygems.org/script/tuf/tuf-bootstrap

 `require 'tuf/key'`

 Generate TUF keys, make sure you are on rubygems.org directory
 
 `tuf-dev-bootstrap config/keys config/tuf`


### Push a gem

 After running the server and rake jobs:work, upload new gem with following command

 `RUBYGEMS_HOST=http://localhost:3000 gem push mygem.gem`
