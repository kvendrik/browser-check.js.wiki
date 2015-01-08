The part where the magic happens is in the [Browsercheck.js](https://github.com/kvendrik/browser-check.js/blob/master/dev/js/classes/browsercheck.js) file. This is where the JavaScript code is ran against the Can I use database.

### Methods

#### `new Browsercheck(featuresJSON, checkVersions)`
Constructs a new Browsercheck instance to work with

##### Parameters

###### featuresJSON
[Customised version](http://github.com/kvendrik/browser-check.js/blob/master/dev/js/libs/caniusedb.js) of the [Can I use features JSON database](http://github.com/Fyrd/caniuse/tree/master/features-json). What is customised about this database is that we added a [`triggers` array](https://github.com/kvendrik/browser-check.js/blob/master/dev/js/libs/caniusedb.js#L9) to each feature. These are keywords that we look for in the code that trigger that specific feature.

###### checkVersions
An [object](http://github.com/kvendrik/browser-check.js/blob/master/dev/js/init.js#L9) with the the first version we check of every browser.

#### `Browsercheck.check(jsCode)`
Checks the given JavaScript code against `featuresJSON` and starts at the given `checkVersions` for that browser.

##### Parameters

###### jsCode
JavaScript code to check.

##### Return
An object with the results ordered by status. Every status has its own object array in which the [details](http://github.com/kvendrik/browser-check.js/blob/master/dev/js/libs/caniusedb.js#L5) are stored for each feature. These details consist of the original `featureJSON` feature details plus an [explanation](http://github.com/kvendrik/browser-check.js/blob/master/dev/js/classes/browsercheck.js#L32) on why the feature failed or passed and the [status](http://github.com/kvendrik/browser-check.js/blob/master/dev/js/classes/browsercheck.js#L33).
```
{
   passed: [{...}, {...}]
   failed: [{...}, {...}]
}
```

#### `Browsercheck.checkFeatureSupported(featureDetails)`
Checks a if a single feature is supported in all the browser versions in `checkVersions`.

##### Parameters

###### featureDetails
Feature details of the feature you would like to check.

##### Return
The method returns an object with the a success boolean and in case a test fails also the details of the browser at which the test failed.

Failed:
```
{
    success: false,
    details: {
        browser: {
            name: <browserName>,
            version: <version>
        }
    }
}
```

Passed:
```
{ success: true, details: null }
```