Prerequisite, make sure you have Database cleaner setup correctly. 

1. Add `cucumber-rails` and `haml-rails` in the `dev` and `test` dependencies in the Gemfile, otherwise cucumber will not understand the views. 

2. Add `selenium-webdriver` to the test environment. This will help in testing the front end with an open browser

3. Add the lines below at the top of the `.feature` file. 
```
@leave_the_window_open
@javascript
```
4. write your features (.feature files) in the feature folder. Then copy the steps (_spec.rb files) and paste them in then step_definitions folder. 
