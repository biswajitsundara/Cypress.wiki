Cypress uses only CSS selectors and has some inbuilt methods that helps in identifying elements on a webpage.

# Cypress Locator Strategy

### 1. Contains
Gets the DOM element containing the text.
<pre>
&lt;button type="submit" class="btn btn-default"&gt;Submit&lt;/button&gt;
</pre>
This can be located using contains method.
<br>`cy.contains("Submit")`
<br>`cy.get(".btn").contains("Submit")`