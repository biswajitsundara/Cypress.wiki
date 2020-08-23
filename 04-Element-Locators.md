Cypress uses only CSS selectors and has some inbuilt methods that helps in identifying elements on a webpage.

# Cypress Locator Strategy

### 1. Contains
Gets the DOM element containing the text.
**<br><br>Example 1:**
<pre>
&lt;button type="submit" class="btn btn-default"&gt;Submit&lt;/button&gt;
</pre>
This can be located using contains method.
<br>`cy.contains('Submit')`

**<br>Example 2:**
<pre>&lt;form class="user_reg" action="/user/reg/do.php" accept-charset="UTF-8" method="post"&gt;
&lt;input type="submit" name="submit" value="Log In"/&gt;
&lt;/form&gt;
</pre>
We can also first locate the form using the class name & then use contains for the button text. 
<br>`cy.get('.user_reg').contains('Log In')`

