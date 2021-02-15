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
We can also use `tagname#id`. Example here = `input#email`

### 2. Select elements by Class name
<pre>
   <b>Synatx:</b> .class
   <b>Desc:</b> Selects all elements with class="intro"
   <b>DOM:</b> &lt;input id="email" class="username" placeholder="Email"&gt;
   <b>Selector:</b> .username
   <b>Example:</b> cy.get('.username').type('biswajit'); 
</pre>
We can also use `tagname.classname` Example here = `input.username`

### 3. Select elements by attribute
<pre>
   <b>Synatx:</b> [attribute=value]
   <b>Desc:</b> Selects all elements with attribute="value"
   <b>DOM:</b> &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   <b>Selector:</b> [type="email"]
   <b>Example:</b> cy.get('[type="email"]').type('biswajit'); 
</pre>

We can also use `tagname[attribute=value] `. Example here = `input[type="email"]`
 
### 4. Select enabled elements
<pre>
   <b>Synatx:</b> [tagname:enabled]
   <b>Desc:</b> Selects every enabled <tagname> element
   <b>DOM:</b> &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   <b>Selector:</b> input:enabled
   <b>Example:</b> cy.get('input:enabled').get('input[type="email"]').type("sundara");
</pre>

### 5. Select child elements
<pre>
   <b>Synatx:</b> parenttagname childtagname (there's a space in between) 
   <b>Desc:</b> Selects all children under the parent tag. Let's say we have a form and under that input elements.
   <b>DOM:</b> 
   &lt;form&gt;
   &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   &lt;input type="password" class="form-control form-control-lg" placeholder="Password"&gt;
   &lt;/form&gt; 
   <b>Selector:</b> form input
   <b>Example:</b> cy.get('form input').type("sundara");
</pre>


# Cypress Locator Strategy

### 1. Get Element 
The get() method gets one or more elements from the DOM based on the CSS selector provided.
<pre>
<b>Syntax:</b>cy.get(locator);
<b>Example1:</b>cy.get('#userid');
<b>Example2:</b>cy.get('input');
<b>Example3:</b>cy.get('input',{timeout:1000});     
</pre>

### 2. Find Element 
Find Elements under parent. If we use `cy.get()` it will search for the element on the entire document
<br>However if we append `find()` and chain it then the scope of the searching will be limited to the parent element
<br>Means it will find elements under the parent element.

<b>DOM:</b>
<pre>   &lt;form&gt;
   &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   &lt;input type="password" class="form-control form-control-lg" placeholder="Password"&gt;
   &lt;/form&gt;
</pre>
<b>Syntax:</b> `cy.get('parentselector').find('childselector') `

<b>Selector:</b>`cy.get('form').find('input');`

This command we can use in tables, list elements etc.


### 3. Select Element By Index
When `cy.get()` method returns a list of elements and we want to select a particular element based on index. 
<br>Then we can use the `eq()` method along with the `get()` method.

<b>DOM:</b>
<pre>   &lt;form&gt;
   &lt;input type="email" class="form-control form-control-lg" placeholder="Email"&gt;
   &lt;input type="password" class="form-control form-control-lg" placeholder="Password"&gt;
   &lt;/form&gt;
</pre>

<b>Selector:</b>`cy.get('selector').eq('index')`

<b>Example:</b>`cy.get('input').eq(0).type("user@test.com");`

Note: The index starts from zero(0)

### 4. Select Element based on text. (Contains)
Using `contains()` method we can fetch DOM element containing the specific text.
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

### 5. Select visible Elements
Cypress supports jquery methods. Let's say you are trying to locate some elements and it has hidden elements too. 
<br>The best way is to filter out the invisible ones and select only the visible elements

<b>Syntax:</b> `cy.get('locator:visible');`

<b>Example:</b> `cy.get(input:visible);`

This will select only input elements those are visible on the page.


### 6. Use Chained methods to locate
Let's say we have lists and we want to follow the below strategy to locate element.
Find the parent list element (ul) 
<br>-> find the list item (li) 
<br>-> Then select the second list item 
<br>-> check the text 
<br>-> Then click

<b>Example:</b>`cy.get('ul.nav.navbar-nav').find('li').eq(1).contains('Sign in').click();`

We can use this type of approach for selecting a navigation menu item, selecting from table, shopping cards etc.

### 7. Iterate over Elements
Lets say we have a menu list and we need to select menu item based on the text. 
<br>In this case we need to iterate over all elements under the menu list and compare with the desired text, 
<br>once found, we need to click on it. Cypress allows us to iterate over elements using `.each()` method

<b>Demo Site:</b> https://react-redux.realworld.io/#/?_k=30112w
<pre>
cy.get('ul.nav.navbar-nav').find('li').each(($el, index, $list) => {

            const menuText = $el.text();
            console.log(menuText);
            if(menuText.includes('Sign in'))
            {
                console.log('condition satisfy');
                cy.wrap($el).click();
            }  
   });
</pre>
Here the `$el` refers to the current element
<br>index is the counter & `$list` is the element list
<br>we can use any cypress command wrapping the `$el` with `cy.wrap`
<br>If we want to use jquery methods then we can directly apply on `$el`.


### 8. Fetch Text From Element
Cypress doesn't have any method to fetch the text. So we need to use Jquery methods.

<pre> 
  cy.get('h1.logo-font').then((ele)=>{
        const text = ele.text();
        cy.log(text);
  })
</pre>

we can use 'invoke' text method also

<pre>
cy.get('h1.logo-font').invoke('text').then( (text => {
      expect(text.trim()).to.eq('conduit')                    
}));
</pre>

### 9. Selects elements with attribute starts with text
<pre>
<b>DOM:</b> &lt;button class="btn btn-lg btn-primary pull-xs-right" type="submit"&gt;Sign in&lt;/button&gt;
<b>Command:</b> cy.get('button[class^="btn"]').should('be.visible').click();
</pre>

### 10. selects all elements with class btn & then filters out having the text Sign in
<pre>cy.get('.btn').contains('Sign in').click();</pre>

<br>Note: Add cypress children(), parent(), parentsUntil(), sibling(), prev(), next()
<br><br>Reference: https://docs.cypress.io/faq/questions/using-cypress-faq.html#How-do-I-get-an-element%E2%80%99s-text-contents