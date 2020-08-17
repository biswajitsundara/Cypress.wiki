The scripts should be placed under `integration/examples`

## practice.spec.js
<pre>
/// <reference types="cypress" />

describe('My First Test', () => {

it('Basic practice website', () => {
    
    cy.visit("http://automationpractice.com/index.php?controller=authentication&back=my-account");
    
    cy.get('#email').type('anmolratanxp@gmail.com');
    cy.get('#passwd').type('automation');
    cy.get('#SubmitLogin').click();
    
    cy.get('.account').invoke('text').then((text => {
      expect(text.trim()).to.eq('Anmol Ratan')
          
          }));
      })
})

</pre>