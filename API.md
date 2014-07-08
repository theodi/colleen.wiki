### Query API
* in a terminal window:

`curl -H "Accept: application/vnd.zooevents.v1+json" "http://event.zooniverse.org/classifications/galaxy_zoo?from=1399935600000&to=1399946400000&per_page=5&page=1"`

* where from=1399935600000&to=1399946400000 are datetime stamps in milliseconds 12 May 2014 23:00:00 -> 13 May 2014 02:00:00

* replace galaxy_zoo with the project name

* Use [http://www.timestampconvert.com/](http://www.timestampconvert.com/)

* Asteroid example:

`curl -H "Accept: application/vnd.zooevents.v1+json" "http://event.zooniverse.org/classifications/asteroid?from=1404731183000&to=1404817583000&per_page=5&page=0" `


### getProjects
[{
name: "andromeda",
display_name: "Andromeda Project",
created_at: "2012-12-04T19:27:41Z",

classification_count_total: 1897369,
classification_count_month: 897369,
classification_count_week: 97369,
classification_count_day: 369,

user_count_total: 10503,
user_count_month: 5000,
user_count_week: 2000,
user_count_day: 100,

countries:[
{
country:"US",
classification_count_total: 1000000,
classification_count_<t>: N,
classification_count_day: 100,

user_count_total: 2000,
user_count_<t>: N,
user_count_day: 30,
},
...

]

}]

### getClassifications
[{
id: 1657665,
location: {
longitude: 36.2527,
latitude: 49.9808,
city: "Kharkiv",
country: "UA"
},
project: "serengeti",
subject: "http://www.snapshotserengeti.org/subjects/standard/5331da091bccd304b6054e1f_1.JPG",
timestamp: "2014-05-06T13:32:28Z",

}]