## How it works
Browser perf is used to collect performance metrics from web pages or hybrid (cordova like) applications for specific scenarios. It measures the [metrics](https://github.com/axemclion/browser-perf/wiki/Architecture#wiki-metrics) that are obtained from various [probes](https://github.com/axemclion/browser-perf/wiki/Architecture#wiki-probes) activated on a page when [actions](https://github.com/axemclion/browser-perf/wiki/Architecture#wiki-actions) are performed on the page. 

## Main Concepts

### Metrics
Browser-perf measures performance metrics. A Metric is a quantifiable number that can be used to get an idea of how well the website or a hybrid app is performing. Examples of metrics include 
* mean time for each frame when Scrolling
* average area that is redrawn on the screen
* Number of layout or paint operations that take more than 16ms (1/60th on a second, for the 60fps rate)
* the rate of memory increase during a checkout activity.
These metrics are actionable and much more useful that raw data like individual paint or layout times. 

### Probes
Probes are data points collected from browser when an action is performed. The raw data from the probe is converted to Metrics. These are events collected from various sources like Chrome Timeline graph, `about:tracing`, `xperf` or frequency of events like request animation frame. 

### Actions 
Interactions like scroll, clicks, etc. are performed on the page. These actions are defined using the Selenium Web driver [wd](https://github.com/admc/wd) module. The actions can be simple things like clicking on buttons, scrolling down the page, or can be complex tasks like a merchant checkout workflow. 

## Control Flow

1. Load URL. 
2. Setup _Metrics_ - eg. initialize counters.
3. Setup _Probes_ - eg. add command line flags to browser, reset logs. 
4. Start _Metrics_ - Start the counter
5. Start _Probes_ - 
6. Perform _Actions_ - eg. scroll, checkout workflow - selenium commands. 
7. As actions are performed, _Probes_ emit data to _Metrics_ 
8. _Actions_ end
9. _Probes_ teardown - eg. close connections, read final logs
10. _Metrics_ teardown - eg. calculate statistics from raw data
11. Get results from all metrics