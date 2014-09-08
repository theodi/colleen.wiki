## Benchmarking
Initial tests were done locally using [jmeter](http://jmeter.apache.org). This is good for getting a feel for ballpark performance, but is difficult to get good results out of because both source and target are on the same machine, and a typical dev machine has lots of other things going on. That said, improvements are usually still evident when re-run in the same environment.

The jmeter test files (.jmx) can be found in the `benchmarks` folder.

In looking for a better way of running benchmarks, we had a go with [loadimpact.com](http://www.loadimpact.com). Loadimpact drives tests from scripts written in Lua - an approximate equivalent of the client config used for jmeter can also be found in the benchmarks folder. The load testing here showed impressive gains when we enabled gzip compression. Unfortunately loadimpact is very expensive, .

Next we tried [blazemeter.com](http://blazemeter.com). This has the advantage that it runs jmeter files, so you can test your config locally, then upload it to run a heavier, more reproducible test. The support people at blazemeter were very helpful.

## Results
An accurate simulation of the WNU browser client requests the timeseries and timeseries_range endpoints around once per minute each, so to do an accurate simulation, we really want several thousand of these simulated clients. Most of the benchmark systems limit how many simultaneous users you can configure (50 on blazemeter), especially in their free testing tier. As a workaround, we configured the browser clients to make requests once per second, about 60 times faster than a real client, allowing a simulated load of around 3,000 users. The app performed fine under this load - the timeseries_range request (despite being dynamic) did not increase in response time even at peak load. The mostly-static timeseries request is served from cache, but response time generally increased with user count. I suspect this is because the response from this request is quite large (about 300k), and at higher loads it was becoming bandwidth-limited, pushing response times up to around 5 seconds. Response time is not a major problem here because it's not interactive, and the browser app can cope with api requests taking up to 1 minute, so there is plenty of breathing room here.

It is possible to do higher load tests if needed, but it will incur some cost to configure higher user counts. Whether it is worthwhile really depends on whether anticipated load will greatly exceed 3,000 users.

Screen shots of benchmark results are in the `benchmarks/results` folder.