Cypress can be easily integrated with Type Script

## 1. Update package.json file
* Install Cypress Typescript `npm install cypress typescript` 
* Install types node `npm install @types/node`
<pre>
"dependencies": {
    "@types/node": "^14.6.2",
    "cypress": "^4.12.1",
    "typescript": "^4.0.2"
  }
</pre>
## 2. Add tsconfig.json
Execute the command to initiate the tsconfig.json with default values `tsc --init --types cypress` 
<pre> {
  "compilerOptions": {
    "target": "es5",                         
    "module": "commonjs",                     
     "lib": ["es5","dom"],                       
    "types": ["cypress","node"],                     
    "esModuleInterop": true,                  
    
    /* Advanced Options */
    "skipLibCheck": true,                    
    "forceConsistentCasingInFileNames": true  
  },
  "compileOnSave": false,
  "include": [
    "**/*.ts"
  ]
}
</pre>

## 3. Add index.ts
By default the cypress/plugins/index.js is available. Delete the file and add index.ts at the same location

<pre>// cypress/plugins/index.ts
/// <reference types="cypress" />
/**
 * @type {Cypress.PluginConfig}
 */
module.exports = (on, config) => {
}
</pre>

## 4. Execute Test
Create a file cypress/integration/basic.ts

<pre>describe('basic test suite', () => {

it('should perform basic google search', () => {

    cy.visit("https://google.co.in");
    cy.get('[name="q"]')
      .type('subscribe')
      .type('{enter}');
       
  });

});
</pre>
## Reference
[https://docs.cypress.io/guides/tooling/typescript-support.html#Install-TypeScript](https://docs.cypress.io/guides/tooling/typescript-support.html#Install-TypeScript)
<br>[https://basarat.gitbook.io/typescript/intro-1/cypress](https://basarat.gitbook.io/typescript/intro-1/cypress)
<br>[https://github.com/TheBrainFamily/cypress-cucumber-preprocessor#typeScript-support](https://github.com/TheBrainFamily/cypress-cucumber-preprocessor#typeScript-support)
