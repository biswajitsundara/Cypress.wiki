Cypress uses only CSS selectors and has some inbuilt methods that helps in identifying elements on a webpage.

# CSS Selectors

### 1. Select elements by ID
<pre>
   <b>Synatx:</b> #id
   <b>Desc:</b> Selects all elements having the id
   <b>DOM:</b> &lt;input id="email" class="form-control form-control-lg" placeholder="Email"&gt;
   <b>Selector:</b> #email
   <b>Example:</b> cy.get('#email').type('biswajit'); 
</pre>

### 2. Select elements by Class name
<pre>
   <b>Synatx:</b> .class
   <b>Desc:</b> Selects all elements with class="intro"
   <b>DOM:</b> &lt;input id="email" class="username" placeholder="Email"&gt;
   <b>Selector:</b> .username
   <b>Example:</b> cy.get('.username').type('biswajit'); 
</pre>

### 3. Select elements by tagname.Classname
<pre>
   <b>Synatx:</b> tagname.class
   <b>Desc:</b> Selects all elements with the tag where class= "classname"
   <b>DOM:</b> &lt;a class="login" href="/my-account.html"&gt;Sign in&lt;/a&gt;
   <b>Selector:</b> a.login
   <b>Example:</b> cy.get('a.login').click(); 
</pre>


### 4. Select elements by attribute
<pre>
   <b>Synatx:</b> [attribute=value]
   <b>Desc:</b> Selects all elements with attribute="value"
   <b>DOM:</b> &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   <b>Selector:</b> input[type="email"]
   <b>Example:</b> cy.get('input[type="email"]').type('biswajit'); 
</pre>

### 5. Select enabled elements
<pre>
   <b>Synatx:</b> [tagname:enabled]
   <b>Desc:</b> Selects every enabled <tagname> element
   <b>DOM:</b> &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   <b>Selector:</b> input:enabled
   <b>Example:</b> cy.get('input:enabled').get('input[type="email"]').type("sundara");
</pre>

# Cypress Locator Strategy

### 1. Contains
Gets the DOM element containing the text.
**<br><br>Example 1:**
<pre>
&lt;button type="submit" class="btn btn-default"&gt;Submit&lt;/button&gt;
</pre>
This can be located using contains method.
<br>`cy.contains('Submit')`
</pre>

**<br>Example 2:**
<pre>&lt;form class="user_reg" action="/user/reg/do.php" accept-charset="UTF-8" method="post"&gt;
&lt;input type="submit" name="submit" value="Log In"/&gt;
&lt;/form&gt;
</pre>
We can also first locate the form using the class name & then use contains for the button text. 
<br>`cy.get('.user_reg').contains('Log In')`

