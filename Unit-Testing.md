### Testing tools

## Grunt

[Grunt](http://gruntjs.com/) is a task runner. Tasks could be anything such as minifying and concatenating assets, creating a local server, or watching files for changes.

## Mocha

[Mocha](http://mochajs.org/) is our framework of choice that takes care of running our test suites. Our goal is to emulate the browser tests within the command line so we can integrate the test results in our continuous integration system. For this, there is a [browser variation](http://mochajs.org/#browser-support) that just requires you to include the mocha.js and mocha.css in an HTML file in addition to your test suite and test file.

## Chai

[Chai](http://chaijs.com/) adds syntactic sugar to your assertions, some utility functions, as well as a plugin interface for any necessary tweaks you might want to build. It is framework agnostic, so you don’t need to use it with Mocha specifically. After using Chai and Mocha together for some time now, I sometimes forget where the line is between the two because they mesh so beautifully.

### For example:

Instead of saying something like `assert.equal(2 - 1, 1)`, you can write your assertions like, `expect(2 - 1).to.equal(1)`.
This makes your assertions more expressive and clearer to see what’s being tested. Chai’s utility functions allow you to be even more expressive when describing object properties, instance types, etc.

_Remember: when testing functions that throw errors, you’ll want to pass the [function reference](http://stackoverflow.com/questions/14966821/testing-for-errors-thrown-in-mocha) or a [bound dunction](http://stackoverflow.com/questions/21587122/mocha-chai-expect-to-throw-not-catching-thrown-errors) reference instead of the actual function invocation._

To use Chai in the browser simply add the **chai.js** file to your test HTML file. If you’re using node, require it as you would any other node module.

## Sinon
[Sinon](http://sinonjs.org/) is another essential part of our toolbox that provides spies, stubs, mocks, and a few additional useful functions for testing:
* **Spies** are functions that record how many times they have been called and with what arguments. These are especially useful when testing callbacks:
```javascript
"test should call subscribers on publish": function() {
    var callback = sinon.spy();
    PubSub.subscribe("message", callback);
    PubSub.publishSync("message");
    assertTrue(callback.called);
}
```
* **Stubs** are like spies but with pre-programmed behavior. Unlike wrapping a function with a spy, when you wrap a function with a stub, that original function is not called. This can be useful for faking AJAX requests where you might not want the actual request to go out. Some valid use cases for stubs are altering flow control or testing a branch of your function that throws an error.
* **Mocks** are similar to stubs because they inherit the spy API and discard the original function implementation. In addition to pre-programmed behavior there are expectations – you will tell the mock to what to expect and verify, usually before any of the test code is written.

We will also be using the **sinon-chai** library that gives us the same expressive power for Sinon methods as we gave to our Mocha assertions.

## Karma

[Karma](http://karma-runner.github.io/), formerly Testacular is a test runner. Karma uses your test framework to run tests in various environments of your choice.

Karma itself doesn’t have a lot of functionality outside of running your tests, so you will probably find yourself installing a couple more Karma plugins to take care extra needs such as code coverage.

## Blanket and Istanbul

[Blanket](https://github.com/alex-seville/blanket) and [Istanbul](https://github.com/gotwarlost/istanbul) are code coverage tools that can instrument your code and tell you just how much of your code your tests run through. We will be using the [grunt-blanket-mocha](https://github.com/ModelN/grunt-blanket-mocha) plugin, which uses Blanket.


***

This is the package.json I have been using
```javascript
{
  "amd": {},
  "volo": {
    "baseUrl": "lib",
    "dependencies": {
      "domReady": "github:requirejs/domReady/2.0.1",
      "webL10n": "github:sugarlabs/webL10n/master"
    }
  },
  "devDependencies": {
    "browserify": "^11.0.1",
    "chai": "^3.2.0",
    "grunt": "^0.4.5",
    "grunt-blanket-mocha": "^0.5.0",
    "grunt-cli": "^0.1.13",
    "grunt-contrib-jshint": "^0.11.2",
    "grunt-contrib-requirejs": "^0.4.4",
    "grunt-karma": "^0.12.0",
    "karma": "^0.13.6",
    "karma-chai": "^0.1.0",
    "karma-chrome-launcher": "^0.2.0",
    "karma-coverage": "^0.5.0",
    "karma-firefox-launcher": "^0.1.6",
    "karma-html2js-preprocessor": "^0.1.0",
    "karma-mocha": "^0.2.0",
    "karma-phantomjs-launcher": "^0.2.1",
    "karma-requirejs": "^0.2.2",
    "load-grunt-tasks": "^3.2.0",
    "request": "^2.60.0",
    "requirejs": "^2.1.20",
    "sinon": "^1.15.4",
    "sinon-chai": "^2.8.0"
  },
  "dependencies": {
    "request": "^2.60.0"
  }
}
```

`npm install` should install all the dependencies and put them in the folder node_modules

I have configured grunt to run karma by default for all three browsers(firefox,chrome,phantom)
My grunt file([GruntFile](https://github.com/Amitjha1412/turtleblocksjs/blob/master/Gruntfile.js)) includes all the basic config to run karma as default.
The test can be started by command `grunt` (or ./node_modules/karma/bin/karma start).

We also need to setup karma with requirejs to be able to read all required files. A new karma configuration file can be started by either copying the karma.conf file from([karma.conf.js](https://github.com/Amitjha1412/turtleblocksjs/blob/master/karma.conf.js)) or by command karma init where we will be presented with the guide.

In order to be able to use karma from command line we need to install karma-cli, the following command can be used to do so
`npm install -g karma-cli`

For configuring requirejs to work with karma we need to tweak the test-main.js file created automatically. The test-main.js can be found here [test-main](https://github.com/Amitjha1412/turtleblocksjs/blob/master/test/js/test-main.js).

**We are now all set to write tests :D. **

**Don’t forget to have a .gitignore file that ensures our node_modules folder isn’t pushed into the repository! **
