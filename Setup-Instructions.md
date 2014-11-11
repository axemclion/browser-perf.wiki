# Getting Started

This page describes the various steps to get started with browser-perf. You can use browser-perf to test the following categories of browsers

- Desktop browsers (Chrome, Safari, Firefox, IE) on your local machine [➤](#testing-desktop-browsers-locally)
- Mobile browsers on device or emulator [➤](https://github.com/axemclion/browser-perf/wiki/Setup-Instructions#testing-mobile-browsers)
- Cordova/Hybrid/WebView apps on emulator and real devices [➤](https://github.com/axemclion/browser-perf/wiki/Setup-Instructions#testing-mobile-cordova-webviewhybrid-applications)
- Desktop browsers (Chrome, Safari, Firefox, IE) hosted on the cloud [➤](https://github.com/axemclion/browser-perf/wiki/Setup-Instructions#testing-browsers-on-the-cloud---saucelabs-or-browserstack)

> Though tests are run using the command line, the [Node API](https://github.com/axemclion/browser-perf/wiki/Node-Module---API) can also be used to run the tests. 

. 
> The examples below record metrics when the page is scrolled. Other actions can also used when recording metrics and can be specified [like this](https://github.com/axemclion/browser-perf/wiki/Node-Module---API#actions).

## Testing Desktop Browsers locally
For testing any local browser, a selenium server is needed. Look at [this section](#installing-and-running-selenium) for more information about installing and running Selenium. 

### Chrome
[ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) needs to be downloaded from [here](https://sites.google.com/a/chromium.org/chromedriver/downloads). You can either start Chromedriver with selenium using `java -jar selenium-server-standalone-2.40.0.jar -Dwebdriver.chrome.driver=chromedriver.exe` or directly by opening the executable . Note that when started directly, the port and path of selenium would be different and the configuration file needs to reflect this. 

To run browser-perf on a website using the command line. Note that the --selenium and --browsers options are not required since they are the default values. 
```bash
$ browser-perf --selenium=http://localhost:4444/wd/hub --browsers=chrome http://yourwebsite.com
```
When only chromedriver is started, 
```bash
$ browser-perf --selenium=http://localhost:9515 --browsers=chrome http://yourwebsite.com
```

### Chrome - Canary Build
Like Chrome, it also needs Chromedriver and can be run in a similar way. The only difference is that it requires an additional configuration specifying where the canary executable resides. The best way to run this would be to specify the configuration in a [file like this](https://github.com/axemclion/browser-perf/blob/master/test/res/chrome_canary.config.json) and then running
```bash
$ browser-perf --config-file=chrome_canary.config.json http://yourwebsite.com
```

### Safari, Firefox
Safari and Firefox do not need any additional installs, the drivers are a part of the standard selenium server. The browser have to be specified to run the tests. 
```bash
$ browser-perf --selenium=http://localhost:4444/wd/hub --browsers=safari http://yourwebsite.com
$ browser-perf --selenium=http://localhost:4444/wd/hub --browsers=firefox http://yourwebsite.com
```
### IE
Internet Explorer requires the [IE driver](https://code.google.com/p/selenium/wiki/InternetExplorerDriver) to be [downloaded](http://selenium-release.storage.googleapis.com/index.html?path=2.43/)(look for IEDriver zip files) and installed. 

## Testing Mobile Browsers

### Chrome on Android
1. Chrome on Android can tested using [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) directly. 
2. Ensure that [adb](http://developer.android.com/tools/help/adb.html) executable is in the path. Then run
```bash
$ browser-perf --selenium=http://localhost:9515 --browsers=android http://yourwebsite.com
```
> Older versions of the Android browsers are not supported. Chrome on emulator not tested, only tested with real device.  

### Safari on iOS
1. Selenium is not required for this. Instead, install [Appium](http://appium.io) using `npm install -g appium` and follow its [setup instructions](http://appium.io/getting-started.html?lang=en).
2. Since additional configuration options are required, a [config file](https://github.com/axemclion/browser-perf/blob/master/test/res/ios-safari-appium.config.json) may be used. 
3. Run `appium` and then browser-perf with the config file. 

## Testing Mobile Cordova (WebView/Hybrid) Applications

### Android 4.4
1. [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) needs to be installed and started.
2. Since additional configuration is required, a [config file like this](https://github.com/axemclion/browser-perf/blob/master/test/res/android-hybrid.config.json) can be used. 
3. The app must already be installed on the device. 
4. The emulator must be started, or the device must be connected. 
5. Note that the `androidActivity` and `androidPackage` need to be changed according to your app. No browser is specified. 
6. Run browser-perf with the config file. 

### iOS 
1. Install [Appium](http://appium.io) using `npm install -g appium` and follow its [setup instructions](http://appium.io/getting-started.html?lang=en).
2. Note that the `bundleId` and `app` must be change. `app` must point to an ipa or a zip file's absolute location. 
3. Run `appium` and start browser-perf with a [config file like this](https://github.com/axemclion/browser-perf/blob/master/test/res/ios-hybrid-appium.config.json). 


## Testing Browsers on the Cloud - Saucelabs or Browserstack
1. [Saucelabs](http://saucelabs.com) and [Browserstack](http://browserstack.com) provides hosted selenium. You would just need to connect to their servers. Note that if the site under test is not accessible over the internet, the [tunnel](https://github.com/jmreidy/sauce-tunnel) module may need to be used. 
2. Set the `selenium` option for the command line or your node module to `ondemand.saucelabs.com` or `hub.browserstack.com`.
3. Set the `username` and `accesskey` parameters to the corresponding user name and access key. This tool will automatically take care of adding the credentials either to the capabilities in case of browserstack or to the selenium url in case of saucelabs. 

--- 

## Installing and running Selenium
1. Ensure that you have java installed
2. Download Selenium [Selenium Server (formerly the Selenium RC Server)](http://docs.seleniumhq.org/download/)
3. Start the selenium server locally using `java -jar selenium-server-standalone-2.40.0.jar -Dwebdriver.chrome.driver=chromedriver.exe`. __Don't forget to correct the filename of the jar and Chrome driver file__
4. Wait till you see the logs that say Selenium has started. You can then start browser-perf tests. 

Alternatively if you have brew, run `brew install selenium-server-standalone`. You can run it with `selenium-server`.
