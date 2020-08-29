* Fixtures are the files containing data to be consumed in the spec files. 
* Cypress has default the folder `fixtures` and all the data files should be kept here
* We can also create sub folders under fixtures to organize our test data
* We can place any file type JSON (most popular), CSV, txt, png, java script, html files etc

## Create the file
cypress/fixtures/credentials.json
<pre>
{
  "email": "abcd@gmail.com",
  "password": "automation"
}
</pre>

## The Spec File

<pre>
/// &lt;reference types="cypress" /&gt;

describe('Fixture Test Suite', () => {

    it('Basic practice website', () => {

        cy.visit("http://automationpractice.com/index.php?controller=authentication&back=my-account");
        cy.fixture('credentials').then((user)=>{

        cy.get('#email').type(user.email);
        cy.get('#passwd').type(user.password);
        cy.get('#SubmitLogin').click();

        })
        
    })
})
</pre>