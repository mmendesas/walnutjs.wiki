Start by creating a simple folder and add **walnutjs** to it

```bash
mkdir demo-qaaut && cd demo-qaaut
npm install walnutjs
```

Create the file **protractor.conf.js** with this content:

```javascript
exports.config = {
    //Change to 'true' if you need to run in a non-angular-website
    onPrepare: function () {
        browser.ignoreSynchronization = true;
    },

    //wait for angular
    allScriptsTimeout: 99999,

    //wait for page load
    getPageTimeout: 60000,

    // The address of a running selenium server.
    seleniumAddress: 'http://127.0.0.1:4444/wd/hub',

    // The port to start the selenium server on, or null if the server should
    // find its own unused port.
    seleniumPort: 4444,

    // Capabilities to be passed to the webdriver instance.
    capabilities: {
        'browserName': 'chrome'
    },

    // set to "custom" instead of cucumber.
    framework: 'custom',  

    // path relative to the current config file
    frameworkPath: require.resolve('protractor-cucumber-framework'),  

    // Spec patterns are relative to the current working directly when protractor is called.
    specs: [
        'test/**/*.feature'
    ],

    // Options to be passed to Cucumber.
    cucumberOpts: {
        // Require files before executing the features.
        require: [
            // use this to define your own custom steps
            'test/step-defs/**/*.js',
            'test/support/**/*.js',

            // walnutjs
            'node_modules/walnutjs/src/step_defs/**/*.js',
            'node_modules/walnutjs/src/support/**/*.js',
        ],
        // Only execute the features or scenarios with tags matching @dev.
        // tags: '@simple_web',
        // Format features (progress, summary, pretty, json)
        format: 'pretty',
    },

    resultJsonOutputFile: './test/results.json',

    // Options to be passed to WalnutJS.
    walnutjsOpts: {
        enableDebugLog: false,          //default is disabled
        // waitElementTimeout: 2000,    //default is 10000
        // evidencesPath: '/evidences/' //default is '/test/logs/'
    }
};
```