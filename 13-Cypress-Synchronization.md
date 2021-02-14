## Overview
* Cypress is asynchronous in nature as it's a java script/type script product. However cypress team has taken care of it in the backend.
* When we write our code. it executes asynchronously but doesn't do anything in the backend it creates a command queue and executes one after another in synchronous way.
* Don't write additional methods for cypress commands to make it synchronous, it will break. For example don't use `async await`
* Don't mix cypress commands and other synchronous commands, use `.then()` to create sequence
* Incase of cypress chained command, it will execute in synchronous way.
* However if we chain non cypress commands like `jquery` etc with cypress commands then it won't run in synchronous way.
* Example: `console.log` is asynchronous so it executes before the cypress test even starts. So use it in conjuction with then command

## Reference
* https://docs.cypress.io/guides/core-concepts/introduction-to-cypress.html#Commands-Are-Not-Promises
* https://www.toolsqa.com/cypress/cypress-asynchronous-nature/