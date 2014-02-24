```
var browserPerf = require('../../');

browserPerf(undefined, function(err, res) {
	if (err) {
		console.log(err);
	} else {
		console.log(res);
	}
}, {
	selenium: 'http://localhost:9515',
	browsers: [{
		browserName: 'android',
		chromeOptions: {
			androidActivity: 'io.cordova.hellocordova.HelloCordova',
			androidPackage: 'io.cordova.hellocordova'
		},
		loggingPrefs: {
			performance: 'ALL'
		}
	}]
});
```