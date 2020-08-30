We can configure cypress settings for our project using the file `cypress.json`

### baseUrl
We can specify the base url in cypress.json & in the spec files when we invoke cy.visit() we will pass the page to append.

<pre>
cypress.json : "baseUrl":"https://google.com"
spec file:cy.visit("/images");
output:It will route to https://google.com/images
</pre>

