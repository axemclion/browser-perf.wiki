## What is browser-perf ?
[browser-perf](http://npmjs.org/package/browser-perf) is a NodeJS based tool that picks up performance data from browser developer tools and converts them to  metrics like frame rates, expensive event handlers, paints, layouts, etc. It runs tests on real browsers using the [Selenium Web driver](http://docs.seleniumhq.org/projects/webdriver/) to mimic typical user interactions like clicking buttons, scrolling a page or typing in content. 

## Why browser-perf ?
Delivering web page content to users as quickly as possible is important. It is equally important to ensure that this downloaded content provides a smooth and responsive user experience. Page scrolls that are [Janky](http://jankfree.org), delays when typing in text boxes or choppy animations are just as bad as pages that take a long time to load. Users spend longer using the page than waiting for it to load and we should ensure that the page renders at 60 frames per second at all times. 

Most modern web browsers have [tools](http://i.imgur.com/zR2f1.gif) that could help identify the [various things that could slow a web page]( http://calendar.perfplanet.com/2013/the-runtime-performance-checklist/) down. However, rapid release cycles make it hard to do regular performance audits. Tools exist to [automate network performance](https://github.com/addyosmani/psi/) audits. It would be great to have a tool that automate the rendering perf audits too. 

## How can I use if for my website? 
Check out [these instructions](https://github.com/axemclion/browser-perf/wiki/Setup-Instructions) to get started. 
Quick Start: Install using `npm install -g browser-perf`, run selenium and then run `browser-perf http://yoursite.com --verbose` to test on Chrome. 
* [Command Line](https://github.com/axemclion/browser-perf/wiki/Command-Line-Usage)
* As a [Node Module](https://github.com/axemclion/browser-perf/wiki/Node-Module---API)

## Which browsers are supported
* On your local machine - Safari, Chrome, Firefox, IE
* On the cloud - Saucelabs, Browserstack
* On Device and Emulators - iOS and Chrome on Android
* Hybrid/Cordova App

## Architecture
[Here](https://github.com/axemclion/browser-perf/wiki/Architecture) are some details about how the tool works. 

## More information/FAQ
See all the [wiki pages](https://github.com/axemclion/browser-perf/wiki/_pages) for more information. You can also look at the **[FAQ](https://github.com/axemclion/browser-perf/wiki/FAQ)** for commonly asked questions. 

## Other Articles/Videos
* Demo of browser-perf command line [link](https://www.youtube.com/watch?v=0HmAFrUCIUI)
* Using browser-perf for Cordova apps [link](https://www.youtube.com/watch?v=TG_eTe_H-s4)

## Contact
If you run into issues when trying to get this set up, please [contact me](http://twitter.com/nparashuram). 