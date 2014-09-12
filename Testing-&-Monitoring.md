### Monitoring

####Heroku
Heroku monitors nodes - if they are idle, they are put to sleep; if they crash they are restarted. Our ping test will prevent them from falling asleep.

####ServerDensity
There are two watchers set up on [ServerDensity](https://theodi.serverdensity.io):
* **We Need Us staging api**
  * This check calls the `/isupdating` URL on the app, which returns a JSON string of `{"status":0}` if data has not been received from the zoon API within the last 6 hours. 
* **We Need Us staging app**
  * This check calls the `/ping` URL on the app, which returns a JSON string of `{"status":1}` if the server script is able to connect to the database and issue a simple query. A positive result here indicates that heroku, node, the app and the database are all working.

Any other failures (such as the servers not responding at all) are reported by the generic "ungrouped" checker.
### Logging

Each worker function logs errors with a function name and error info. See [Heroku logs](https://devcenter.heroku.com/articles/logging).

### Tests

The test scripts test the main workers. Tests can be run manually using `grunt jasmine`.

### Working tests
server.js - API between our local database and a client (index.html, chart.html). the timeseries data

* checks that it can make a call to the endpoints and it gets a response in JSON format
* test currently says if I call this do I get JSON back.
* enhanced testing would be to check the format of the JSON to see if it's exactly what we need. Not needed as format errors caught elsewhere.

worker.js - background process that asks the Zooniverse API for data and stores that data in the correct format in the local database. It also calculates the timeseries transformations on the data stored locally to populate another table in the same database.

* test retrieves data from the zoon API and puts it into test a database and compares contents of the data received to a chunk of hardcoded data in the correct format. This tests the worker.js code, and should be run each time worker.js is changed to ensure the data retrieval process isn't broken.

Tests not done
* housekeeping - to check the un-required data isn't backing up in the database
* timeseries - to check the timeseries data is correct (can be matched to a hardcoded timeseries in the same way that the zoon API data is tested

======

KS Concerns around node.js rather than python
* what will happen to the database if it gets a lot of users? - no answer to this yet. load balancing? How does Heroku manage this?

We are using the [Jasmine-node](https://github.com/mhevery/jasmine-node) framework.
Note - KS had to rollback Jasmine-node version to prevent tests hanging. 

### These tests not done by KS at granular level:
test type | component | file | function | test description
----------|-----------|------|----------|-----------------
 unit    | worker    | worker.js | connect | successfully connects to DB  
 unit    | worker    | worker.js | connect | fails gracefully if DB not available
 unit    | worker    | worker.js | disconnect | successfully disconnects from DB if connected
 unit    | worker    | worker.js | disconnect | fails gracefully if not already connected (?)
 unit    | worker    | worker.js | worker_init | loads config from config.json file
 unit    | worker    | worker.js | worker_init | sensible action if config.json file is missing
 unit    | worker    | worker.js | worker_init | loads project list from projects.json file
 unit    | worker    | worker.js | worker_init | sensible action if projects.json file is missing
 integration    | worker    | worker.js | startWorker | tbd
 integration    | worker    | worker.js | startLoop | not used (?)
 integration    | worker    | worker.js | startScheduler | tbd
 integration    | worker    | worker.js | startFetch | tbd
 integration    | worker    | worker.js | fetchNext | tbd
 integration    | worker    | worker.js | endFetch | tbd
 unit    | worker    | worker.js | fetchProjectData | too much going on in this, should be decomposed
 unit    | worker    | worker.js | getTimeOfLastProjectUpdate | returns correct time if project exists & has update
 unit    | worker    | worker.js | getTimeOfLastProjectUpdate | returns None if project does not exist or no updates
 unit    | worker    | worker.js | getTimeOfLastProjectUpdate | throws error if project table doesn't exist
 unit    | worker    | worker.js | removeClassifications | successfully removes correct classifications 
 unit    | worker    | worker.js | removeClassifications | throws error if project table doesn't exit
 unit    | worker    | worker.js | removeClassifications | throws error if given updateMS time in future
 unit    | worker    | worker.js | setProjectsUpdateTime | successfully sets update time for project given sane input
 unit    | worker    | worker.js | setProjectsUpdateTime | throws error if project table doesn't exist
 integration    | worker    | worker.js | startUpdateTimeSeries | tbd
 integration    | worker    | worker.js | updateNextTimeSeries | tbd
 integration    | worker    | worker.js | endUpdateTimeSeries | tbd
 unit    | worker    | worker.js | updateTimeSeries | successfully updates timeseries given sane data
 unit    | worker    | worker.js | updateTimeSeries | throws error if timeseries table doesn't exit
 unit    | worker    | worker.js | updateTimeSeriesInterval | this will need MANY tests as it does updates on many timescales and two different data types
 unit    | worker    | worker.js | removeTimeSeriesItems | successfully removes items given sensible input
 unit    | worker    | worker.js | removeTimeSeriesItems | throws error if project table doesn't exit
 unit    | worker    | worker.js | removeTimeSeriesItems | throws error if given updateMS time in future
 unit    | worker    | worker.js | ~~getZooonAPIProjects~~ (sic)| not actually used anywhere, even correctly spelled
 unit    | server    | server.js | sensible action if projects.json file is missing
 unit    | server    | server.js | sensible action if config.json file is missing
 unit    | server    | routes/ classifications.js | for each route, correct response with sensible input