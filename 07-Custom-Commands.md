* We can create new custom commands or modify existing cypress commands
* These custom commands are nothing but a bunch of reusable code wrapped into a function
* The place to define or overwrite commands is in cypress/support/commands.js file, since it is loaded before any test files are evaluated
* Remember never jump on to create so many custom commands it will over complicate things.
* Select a suitable code block to put it as 