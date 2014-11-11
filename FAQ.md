# Frequently asked questions

### How do I run tests like clicking buttons instead of simply scrolling the page?
Use the browser-perf [node module](https://github.com/axemclion/browser-perf/wiki/Node-Module---API), and define [custom actions](https://github.com/axemclion/browser-perf/wiki/Node-Module---API#actions). 

### How can I test a page that requires login?
You can [use the `prescript` option](https://github.com/axemclion/browser-perf/wiki/Node-Module---API#prescript) to log in and ensure that a cookie is set. When running the test, the cookie will still be used and you will be able to test the page as a logged in user. For example, with the node API, pass the following to the `prescript` option.

```javascript
... // other config options for browser-perf
prescript: browserPerf.actions.login({
  username: {
    field: 'CSS_for_Username_textbox_in_form',
    value: 'Username_to_be_typed'
  },
  password: {
   field: 'CSS_for_Password_textbox_in_form',
   value: 'password_to_be_typed'
  },
  submit:{
    field: 'Submit_Button_CSS_Selector_In_Form'
  }
})
```

### Any recommendations on how to store and view this data later? 
[Perfjankie](http://npmjs.org/package/perfjankie) is a module built on top of browser-perf that saves the results and HTML to display graphs in a CouchDB database. We use it for generating graphs like [this](http://nparashuram.com/perfslides/perfkankie) and [this](http://nparashuram.com/bootstrap-perf). 

### What if I run into errors/cannot run the tests? 
The steps to debug the issue would be 

1. Is selenium running?
2. Can you open a browser using selenium? You can use the [wd](http://npmjs.org/package/wd) module directly to see if selenium works. 
3. Run browser-perf with a `debug` flag and `verbose` flags. This will leave the browser windows open after the tests and give you extensive logging.
4. Contact us if you still encounter issues.  
