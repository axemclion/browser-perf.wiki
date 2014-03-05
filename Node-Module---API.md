# API

When using it as a node module do a `require(browser-perf)` after installing it using `npm install --save browser-perf`.

## Usage

```
var browserPref = require('browser-perf');
browserPerf('http://url-to-test.com', function(err, res){/*callback*/}, options);
```

The callback function is invoked after all URL is tested on all the browsers. The callback is passed 2 arguments - error and results. They are both arrays, with one entry per browser that the URL was tested on. 
More details about the options object below. 

## Options
The options object is a set of key value pairs as follows

### 

## Full 

