* https://github.com/zooniverse/live.zooniverse.org - code for front end of zoo live
* https://github.com/zooniverse/zoo-event - code for the data endpoint
* http://live.zooniverse.org/classifications/100 - the data endpoint
* https://github.com/zooniverse/zoo-event/blob/master/src/zoo_live/system.clj - contains list of projects [BROKEN]
* https://www.zooniverse.org/analytics?days=31  - analytics
* https://api.zooniverse.org/projects/ - projects

There is an API endpoint that lists the projects at https://api.zooniverse.org/projects/list - these are just the projects on our current infrastructure.

Also here is a queryable JSON feed of data. If you want to do a query with curl, for example: 

curl -H "Accept: application/vnd.zooevents.v1+json" "http://event.zooniverse.org/classifications/galaxy_zoo?from=(timestamp in ms)&to=(timestamp in ms)&per_page=(nolimit yet)&page=(page_no)”

i.e. For midnight-mightnight 13-14 May 2014:

curl -H "Accept: application/vnd.zooevents.v1+json" "http://event.zooniverse.org/classifications/galaxy_zoo?from=1399939200000&to=1400025600000&per_page=200&page=1"

Will get you a JSON array of results. The timestamps have to be milliseconds since the Unix Epoch. So the result of running `date +%s` in your terminal times 1000.

You could use that to ingest, per-project every N hours for the last N hours classifications, for example.
