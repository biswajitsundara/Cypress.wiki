We can configure cypress settings for our project using the file `cypress.json`

### baseUrl
We can specify the base url in cypress.json & in the spec files when we invoke cy.visit() we will pass the page to append.

<pre>
cypress.json : "baseUrl":"https://google.com"
spec file:cy.visit("/images");
output:It will route to https://google.com/images
</pre>
* If we want to override the configuration in spec file then `Cypress.config('baseUrl', "");`
* We can override in command line like this : `set CYPRESS_BASE_URL=https://staging.app.org && npm run cypress:open`

## env
We can use environment variables to run our tests with different parameters. There are different approaches how we can define the environment variables, one common approach is to use in `cypress.json` file
<pre>
"env": {
    "environment":"qa"
  }
</pre>
* We can read the value in spec file this way `const qaurl=Cypress.env("environment");`
* We can change it in run time. `node_modules\.bin\cypress run --env environment=qc`

## Reference
[https://docs.cypress.io/guides/references/configuration.html#Options](https://docs.cypress.io/guides/references/configuration.html#Options)
<br>[https://docs.cypress.io/guides/guides/environment-variables.html#Setting](https://docs.cypress.io/guides/guides/environment-variables.html#Setting)




