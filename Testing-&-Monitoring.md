### Tests

test type | component | file | test description
----------|-----------|------|-----------------

 unit    | worker    | worker.js | function 'connect' successfully connects to DB  
 unit    | worker    | worker.js | function 'connect' fails gracefully if DB not available
 unit    | worker    | worker.js | function 'disconnect' successfully disconnects from DB
 unit    | worker    | worker.js | function loads project list from projects.json file
 unit    | worker    | worker.js | sensible action if projects.json file is missing
 unit    | worker    | worker.js |
 unit    | worker    | worker.js |
 unit    | worker    | worker.js |
 unit    | server    | server.js | sensible action if projects.json file is missing
 unit    | server    | server.js |

### To Do
* ensure error logging is specific and relevant to the error, so Heroku logs can be understood.