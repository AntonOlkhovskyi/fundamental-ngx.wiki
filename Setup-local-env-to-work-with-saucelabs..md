In order to create a connection from your local env to saucelabs you need tack steps below : 
* add fake domain name sap.dev to you hosts file to target the localhost.
 `127.0.0.1    sap.dev`
* add SAUCE_USERNAME and SAUCE_ACCESS_KEY variables to you env globally. 
In order to do that you can update your bash_profile file with this variables
`export SAUCE_USERNAME='<Your_Sauce_Username>'`
`export SAUCE_ACCESS_KEY='<Your_Sauce_Access_Key>'`

Note: You can find your saucelabs credentials by login to the Saucelabs by SAP [SSO](https://pages.github.tools.sap/saucelabs/) authorization. 
Once you are logged in on the top-right menu select ACCOUNT => User settings. Copy your User Name and Access Key which need to be used as SAUCE_USERNAME and SAUCE_ACCESS_KEY accordingly.

Now you all set: 
To run the tests use `npm run e2e:ci` command. It will serve the application and execute all the e2e tests on the saucelabs against your local env. 