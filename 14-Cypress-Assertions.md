Cypress uses Chai library for assertions. Below are some commonly used assertions.

## Size
Let's say we are validating the number of rows in a table, or number of items under a list.
<pre>cy.get('li').should('have.length',3);</pre>

## Have text
If we want to validate if the element has the text
<pre>cy.get('h1.logo-font').should('have.text','conduit');</pre>

## Visible
We want to check the element is visible before performing the click operation.
<pre>cy.get('.btn').contains('Sign in').should('be.visible').click();</pre>