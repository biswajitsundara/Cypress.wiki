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

## 5. Create feature file
The feature file needs to be under integration. `cypress\integration\Login.feature`
<pre>
@smoke
Feature: Login to website

Scenario:
Given I am at the login page
When I enter credentials
Then I landed on home page
</pre>

## 6. Create step definition file
The step definition file needs to be under integration and the folder name should be same as the feature file name.
<br>The feature file name is `Login.feature` so step definition should be in `cypress\integration\Login\login.js`
<pre>
Given ('I am at the login page', () => {
    cy.visit("http://automationpractice.com/index.php?controller=authentication&back=my-account");
})

When ('I enter credentials', () => {
    cy.get('#email').type('myname@gmail.com');
    cy.get('#passwd').type('automation');
    cy.get('#SubmitLogin').click();
})

Then ('I landed on home page', () => {
    cy.get('.account').invoke('text').then((text => {
        expect(text.trim()).to.eq('myname');
            }));
})
</pre>

## 7. Execute the Test
* Open Test Runner & execute the feature file `Login.feature`
* In terminal enter the command `node_modules\.bin\cypress run --browser chrome Login.feature`
* We can use tags to run specific scenario(s) this way. `node_modules/.bin/cypress run --browser chrome TAGS='smoke'`
* We can also mention the command in package.json this way
<pre>
"scripts": {
    "test": "node_modules/.bin/cypress run --browser chrome TAGS='smoke'",
    "cypress:open": "cypress open"
  }
</pre>
Then for executing the test, just enter the command `npm run test`