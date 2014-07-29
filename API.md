### Query API
* in a terminal window:

`curl -H "Accept: application/vnd.zooevents.v1+json" "http://event.zooniverse.org/classifications/galaxy_zoo?from=1399935600000&to=1399946400000&per_page=5&page=1"`

* where from=1399935600000&to=1399946400000 are datetime stamps in milliseconds 12 May 2014 23:00:00 -> 13 May 2014 02:00:00

* replace galaxy_zoo with the project name

* Use [http://www.timestampconvert.com/](http://www.timestampconvert.com/)

* Asteroid example:

`curl -H "Accept: application/vnd.zooevents.v1+json" "http://event.zooniverse.org/classifications/asteroid?from=1404731183000&to=1404817583000&per_page=5&page=0" `

