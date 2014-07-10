### Tests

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
 unit    | worker    | worker.js | updateTimeSeriesInterval | tbd
 unit    | worker    | worker.js | removeTimeSeriesItems | tbd
 unit    | worker    | worker.js | getZooonAPIProjects (sic)| not actually used anywhere, even correctly spelled
 unit    | worker    | worker.js | startLoop | not used (?)
integration    | worker    | worker.js | startScheduler | tbd
 unit    | worker    | worker.js | fetchNext | tbd
 unit    | worker    | worker.js | fetchProjectData | tbd
 unit    | worker    | worker.js | removeClassifications | tbd
 unit    | worker    | worker.js | setProjectsUpdateTime | tbd
 unit    | worker    | worker.js | updateTimeSeries | tbd
 unit    | worker    | worker.js |  | tbd
 unit    | worker    | worker.js |  | tbd
 unit    | worker    | worker.js |  | tbd
 unit    | worker    | worker.js |  | tbd
 unit    | worker    | worker.js |  | tbd
 unit    | server    | server.js | sensible action if projects.json file is missing
 unit    | server    | server.js | hello

### To Do
* ensure error logging is specific and relevant to the error, so Heroku logs can be understood.