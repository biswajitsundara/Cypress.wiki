Cypress can be integrated with BDD (cucumber)

## 1. Install Cypress Cucumber
Use the command to install the cypress cucumber : `npm install --save-dev cypress-cucumber-preprocessor`

## 2. Configure Cypress Plugin
Add cucumber to the plugins, go to `cypress/plugins/index.js` and add the below code
<pre>
const cucumber = require('cypress-cucumber-preprocessor').default

module.exports = (on, config) => {
  on('file:preprocessor', cucumber())
}
</pre>

## 3. Update Cypress.json
Cucumber uses feature files and to make cypress recognize the files, add the below code in `cypress.json`
<br>`"testFiles": "**/*.feature" `

## 4. Update Package.json
Add the below code in `package.json`
<pre>
"cypress-cucumber-preprocessor": {
    "nonGlobalStepDefinitions": true
  }
</pre>