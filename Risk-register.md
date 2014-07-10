### longevity
* hosting maintenance (server-side and client-side: browser upgrades, security, etc )
* on-going documentation and usage analysis
* zoon data: reliability and format
* adding new project

### interim launch
* network connectivity
* time to prep trailer (and content for)
* KS absence (standby cover?)

### Heroku hosting
* usage spikes
* database growth (size impacts monthly fee)
* what is likely to break? client and server side (minimised by using [Heroku](https://www.heroku.com/))
* platform fail - we have to trust someone
* sleeping dynos - it seems web dyno's sleep but workers do not. We can have 2 web dynos running when deployed. [https://devcenter.heroku.com/articles/dynos#dyno-sleeping](https://devcenter.heroku.com/articles/dynos#dyno-sleeping)

### API
* the endpoint is open to anyone (potential for someone to repeatedly ask for data). Ask Zoon if they have any problems. Check Heroku can monitor this type of activity. Drink camomile tea.

