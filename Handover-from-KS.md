OVERVIEW

System overview diagram.


GENERAL INSTRUCTIONS

I endeavoured to keep the main README.md up to date as I went, and I
believe that it should be possible for someone new to the project to
get either a local or heroku version of the system set up and running
following the instructions there. Any information such as
keys/passwords/settings specific to either the live or staging
instances (and associated databases or monitoring services) will be
found in the Technical Resources shared google doc.

ENVIRONMENTS

There is one environment variable of particular importance: NODE_ENV.
All our code expects this to be set to one of 'prod', 'staging',
'dev', or 'test' and the appropriate config files will be loaded
accordingly. 'prod' (short for 'production') is meant to run on our
live instance (powerful-retreat), 'staging' should run on our test
instance (quiet-cove), 'dev' on local laptops and 'test' also on local
laptops.

There is a corresponding set of cleardb database instances to go with
the various app environments. The details for these are in the
Technical Resources document. Only the production database is a paid
instance, all the others are free tier and hence limited in size. I
mention this as a possible gotcha when running the staging app with
the staging DB. If the DB fills up to the size limit it will just stop
responding. Just something to look out for. It's worth making sure
that the staging version of the worker.js process is configured such
that the 'housekeeping' function keeps the DB within its size limit.
Up until now we have been pretty relaxed about running the staging app
with the production db, as there is not a production app running. Once
the production app goes live it will become important to use the
production db with the production app and the staging db with the
staging app.

TESTING

In order to run test specs from the command-line, the jasmine-node
module needs to be installed globally. This is done with 'sudo npm
install jasmine-node -g'. Tests can then be run from the project root
directory with 'jasmine-node spec/*'.

MONITORING

The license key(s) for the New Relic monitoring service are in the
Technical Resources document and the staging app is configured to use
this. It can easily be removed by deleting the require('newrelic')
line from server.js if you decide it is not appropriate for the
project (which seemed to be the direction indicated).

The data/findgaps.sql script might prove useful for identifying gaps
in the classifications table due to Zoon API outages.

