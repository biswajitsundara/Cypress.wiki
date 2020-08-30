We can configure cypress settings for our project using the file `cypress.json`

### baseUrl
We can specify the base url in cypress.json & in the spec files when we invoke cy.visit() we will pass the page to append.

<pre>
cypress.json : "baseUrl":"https://google.com"
spec file:cy.visit("/images");
output:It will route to https://google.com/images
</pre>


## env
We can use environment variables to run our tests with different parameters. There are different approaches how we can define the environment variables, one common approach is to use in `cypress.json` file
<pre>
"env": {
    "environment":"qa"
  }
</pre>
* We can read the value in spec file this way `const qaurl=Cypress.env("environment");`
* We can change it in run time. `node_modules\.bin\cypress run --env environment=qc`

## defaultCommandTimeout
This is in milliseconds, cypress will wait until this time for all DOM based commands before throwing time out.
<br>`{"defaultCommandTimeout":4000}`

## pageLoadTimeout
cy.go(), cy.reload() commands fire the page load events and it waits for the time mentioned before throwing time out error.
<br>`{"pageLoadTimeout": 60000"}`


## testFiles
We can explicitly define which are our test files by specifying the name or file pattern. Also remember if we want to execute files in a particular order then we can specify the file names here and it will follow the sequencing.
<pre>
"testFiles": [
        "practice.js",
        "google.js",
        "basictests/*.js",
        "complextests/*.js"
    ] 
</pre>

## Overriding in Command Line

* Open Test Runner: `node_modules\.bin\cypress open --config pageLoadTimeout=30000,baseUrl=https://myapp.com`
* Run tests from a specific folder `node_modules\.bin\cypress run --config integrationFolder=tests,videoUploadOnPasses=false`
* Run tests on a browser with specific height, width `node_modules\.bin\cypress run --browser chrome --config viewportWidth=1280,viewportHeight=720`

## Overriding Configuration
We can modify configurations using `Cypress.config()`
* Change the base url. `Cypress.config('baseUrl', "https://facebook.com");`
* Reset the base url. `Cypress.config('baseUrl', "");`
* Change the page load time out value `Cypress.config('pageLoadTimeout', 100000);`
* If we change anything using this method then the scope of the change is limited to only the spec file.

## What else can be configured
* port, reporter, retries
* timeouts
* folders/files
* screenshots
* videos
* browser
* view port
<br>Check the complete list in cypress website - [https://docs.cypress.io/guides/references/configuration.html#Options](https://docs.cypress.io/guides/references/configuration.html#Options)

## How to Check Applied Configuration
Open the test runner & go to `settings tab`

## Reference
[https://docs.cypress.io/guides/references/configuration.html#Options](https://docs.cypress.io/guides/references/configuration.html#Options)
<br>[https://docs.cypress.io/guides/guides/environment-variables.html#Setting](https://docs.cypress.io/guides/guides/environment-variables.html#Setting)




