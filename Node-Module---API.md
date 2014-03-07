# API

When using it as a node module do a `require(browser-perf)` after installing it using `npm install --save browser-perf`.

## Usage

```
var browserPref = require('browser-perf');
browserPerf('http://url-to-test.com', function(err, res){/*callback*/}, options);
```

The callback function is invoked after the URL is tested on all the browsers. The callback is passed two arguments - error and results. They are both arrays, with one entry per browser that the URL was tested on. 
More details about the options object below. 

## Options
The options object is a set of key value pairs as follows

### configFile __No default value__
A configuration file can be used to specify all the option. This is a JSON file with all the keys and values as described in this section. Any values specified directly in the object overrides the value in the configuration file. The path of this file is relative to the current working directory.

### selenium __http://localhost:4444/wd/hub__
The address where the selenium server is running. See [setting up selenium](https://github.com/axemclion/browser-perf/wiki/Setup-Instructions#wiki-selenium-setup) on information on how to get started with selenium. This can be an object like described [here](https://github.com/admc/wd#indexed-parameters) or a URL string. Some examples of the possible values for this key are 

* `http://localhost:4444/wd/hub` for a local installation of selenium
* `http://localhost:9515/` to directly connect to a chrome driver running locally
* `ondemand.saucelabs.com`, `ondemand.saucelabs.com/wd/hub` or `http://ondemand.saucelabs.com` to connect to selenium running on Saucelabs
* `{ hostname: '127.0.0.1',port: 4444, user: 'username', pwd: 'password'}` to connect to selenium that is password protected locally

### browsers

## Full Options Object
An example options object may look like the following
```
```

