Welcome to the JSUnitFW(Javascript unit testing framework) wiki!

**Assumption**: your local machine should have Node JS and NPM latest version!!!

**Setup**: Commands to set up Protractor/Web-driver in your env
 1) sudo npm install -g protractor
 2) sudo npm install protractor-jasmine2-screenshot-reporter
 3) sudo webdriver-manager update
 4) webdriver-manager start   -leave it in a separate terminal 
 5) git clone https://github.com/goviraja/JSUnitFW.git on your local box and move on to "test" folder 
 6) protractor ./test/protractor/conf.js

Note: By default, it launches chrome browser, if you need to switch to firefox it will launch firefox.
eg: protractor ./test/protractor/conf.js --browserName=firefox

**Files**: version 1.0 

1. conf.js  - Protractor configuration file
2. ss-spec.js - Smartship test cases
3. mochaConfig.js - Runner configuration for Mocha 
4. env.js - Environment variables and parameters/config settings.

What we have now?:  Login/Logout scenario and you can build any scenarios based on your page implementations!!!

**Reports**: please look at the reports at:  /test/protractor/screenshots
Note: smartship-report.html is the report file for all your test cases.