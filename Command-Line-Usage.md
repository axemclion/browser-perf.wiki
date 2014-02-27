# Command Line

## Usage
`$ browser-perf url options`

where url is the url of the page to load. 

### Options
- *-s* *--selenium=* Url where the selenium server is running. This could be 
  - `http://localhost:4444/wd/hub` for a local selenium
  - `ondemand.saucelabs.com` for testing on saucelabs
  - `hub.browserstack.com` when testing on browserstack
  - `localhost:9515` when chromedriver is started directly. 

- *-u* *--username=* the username for browserstack or saucelabs. The app automatically sets it in the capabilities object in case of browser stack, or in selenium url in case of saucelabs.

- *-a* *--accesskey* the secret access key for saucelabs or browserstack. 

- *-c* *--config-file* Specify a configuration file. This config file contains the JSON object specified in this options object. Options specified in the command line override those specified in the config file. See [here](https://github.com/axemclion/browser-perf/tree/master/test/res) for sample config files. 

- *--pre-script-file* A selenium script to run before starting to measure the metrics. Usually used for login

- *-b* *--browsers* A comma separated list of browsers. For specifying detailed browser configuration, the config file can be used. See the browser config API for details on how this can be configured. 