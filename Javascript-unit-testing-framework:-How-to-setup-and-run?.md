Welcome to the JSUnitFW(Javascript unit testing framework) wiki!

 Commands to set up Protractor/Web-driver in your env :
 1) sudo npm install -g protractor
 2) sudo webdriver-manager update
 3) webdriver-manager start   -leave it in a separate terminal 
 4) git clone https://github.com/goviraja/JSUnitFW.git on your local box and move on to "test" folder 
 5) protractor ./test/protractor/conf.js

files: version 1.0 

1. conf.js  - Protractor configuration file
2. ss-spec.js - Smartship test cases
3. mochaConfig.js - Runner configuration for Mocha 
4. env.js - Environment variables and parameters/config settings.