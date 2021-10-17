Cypress can be easily integrated with Type Script

### 1. Create an empty folder
`mkdir demoproject`

This will create an empty folder with name `demoproject`
### 2. Convert the project to node project
`npm init --y`

This will create `package.json` file with default options.
### 3. Install cypress
`npm install cypress`

This will install the latest cypress version and the dependency will be added to `package.json` file.

### 4. Then open cypress so that the skeleton will be populated
`node_modules/.bin/cypress open`

The cypress test runner will be opened and it will populate the default cypress folder structure.
### 5. Create a dummy test with .js extension
Create a test file under `integration` folder
<pre>
describe('demo test suite', ()=&gt;{

   it('demo test case',()=&gt;{
    
      cy.log('Hello world');
   })

})
</pre>

### 6. Install typescript
* `npm install typescript`
* `npm install @types/node`

This will install the typescript and add the dependency to `package.json file`

### 7. Add index.ts
Change the file extension `plugins/index.js` to `index.ts` below code should be already available.

<pre>
// cypress/plugins/index.ts

/// &lt;reference types="cypress" /&gt;

/**
 * @type {Cypress.PluginConfig}
 */
module.exports = (on, config) =&gt; {
}
</pre>

### 8. Add tsconfig.json

`tsc --init`

This will generate `tsconfig.json` file with below codes.
<pre>
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["es5", "dom"],
    "types": ["cypress","node"]
  },
  "include": ["**/*.ts"]
}
</pre>

### 9. Create the typescript test 
* Change the file extension from `.js` to `.ts` for the file created at step #5
* Launch the test runner and run the file.
* It should work fine.

## Reference
[https://docs.cypress.io/guides/tooling/typescript-support.html#Install-TypeScript](https://docs.cypress.io/guides/tooling/typescript-support.html#Install-TypeScript)
<br>[https://basarat.gitbook.io/typescript/intro-1/cypress](https://basarat.gitbook.io/typescript/intro-1/cypress)
<br>[https://github.com/TheBrainFamily/cypress-cucumber-preprocessor#typeScript-support](https://github.com/TheBrainFamily/cypress-cucumber-preprocessor#typeScript-support)
