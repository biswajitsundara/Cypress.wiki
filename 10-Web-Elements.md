# Handling Web Tables
Cypress can handle web tables. This HTML element starts with tag &lt;table&gt; and for each row there's a &lt;tr&gt; and for each column there's a &lt;td&gt; tag. Based on the nature of the web element there are two types of web tables 
* static - The row & column count remains same  
* dynamic - The row & column count changes during run time.

### 1. Validate the value anywhere in the table.
<pre>
cy.visit("http://testautomationpractice.blogspot.com/");
cy.get("table[name='BookTable']").contains('td', 'Selenium').should('be.visible');
</pre>

### 2. Validate the value in a specific row/column
<pre>
cy.visit("http://testautomationpractice.blogspot.com/");
const i = 3, j = 3;
cy.get("table[name='BookTable'] > tbody > tr:nth-child(" + i + ") > td:nth-child(" + j + ")")
  .contains('Java')
  .should('be.visible');
</pre>

### 3. Validate the value in the same row of another value.
<pre>
cy.visit("http://testautomationpractice.blogspot.com/");
cy.get("table[name='BookTable'] > tbody > tr td:nth-child(2)").each(($e, index, $list) => {

            const text = $e.text();
            if (text.includes("Amod")) {
                cy.get("table[name='BookTable'] > tbody > tr td:nth-child(1)")
                   .eq(index).then(function (bname) {
                    const bookName = bname.text();
                    expect(bookName).to.equal('Master In Java');
                })
            }

     });
</pre>

### 4. Validate content of a row
<pre>
cy.get('td').contains('Learn Java').parent('tr').within(() => {
            // all searches are automatically rooted to the found tr element
            cy.get('td').eq(1).contains('Mukesh')
            cy.get('td').eq(2).contains('Java')
            cy.get('td').eq(3).contains('500')
 })
</pre>

### 5. Find the number of rows and columns
<pre>
const rows= cy.get("table[name='BookTable'] > tbody > tr").its('length');
const cols = cy.get("table[name='BookTable'] > tbody > tr th").its('length');
console.log(rows)
console.log(cols)
</pre>