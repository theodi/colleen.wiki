### DRAFT in progress

main work will be webpage which renders data about classifications fed by ajax calls to a dataserver endpoint.

the dataserver will be a server-side app which functions as a proxy to either:

* the Zoon data server
* our local historical data server

depending on availability of the former.

for the interim install, all can be hosted on a standalone machine (laptop) with ideally a connection to the internet to get live Zoon data.

for the eventual public/live version, we need to determine if it is possible for the commissioning organisation to host a Node.js app backed by Mongodb.

### Notes
* does it matter about where the data is stored (geographically, EU vs US licensing)
* usage analytics must be built in. ODI Google Analytics will be applied, plus some Heroku stuff for back end?