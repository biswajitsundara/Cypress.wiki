# Cypress Basics
Cypress is the next generation automation tool that aims to solve all the pain points of QA teams. It emphasizes on generating flack resistant reliable automation scripts

* It can `automate anything` that runs on a browser
* It supports all technologies angular/non angular, react etc
* Cypress can automate `API testing` also
* Scripts are written in `Java Script`
* Uses `Mocha` as Testing Framework & `Chai` assertion library
* The community edition is `free` but it has licensed version also
* The licensed version has `dash board` service which is not in the community edition
* Cypress directly interacts with browser DOM so it's different from Selenium
* Because Selenium uses browser drivers to interact with browsers

## Benefits of using Cypress
* Cypress has automatic waiting mechanism so it really helps reducing flaky tests
* It offers time travel, we can easily check how exactly the DOM is changing for every step
* It captures all the screenshots/videos that helps in debugging
* We can modify the script and upon save it will automatically execute if it's in run mode.
* Cypress can automate UI+API both so we have more control on automating the application

## Limitations of Cypress
* Cypress doesn't and will never support multiple tabs
* Similarly it doesn't support multiple browsers (windows)
* It doesn't support domain change, means (your site -> third party site) won't work.
* It doesn't support any other protocols except "https" or "http" 

## Folder Structure
When we open the cypress tool for the first time, it will populate a skeleton or folder structure

* **Fixtures** : Input files should be stored under this folder.
* **Integration** : The test scripts needs to be stored under this folder
* **Plugins** : Plugins enable you to modify the node process running outside of the browser, means using this we can change cypress configuration. One good example here will be when we will integrate cucumber with cypress, we use plugins for the same.
* **Support** : We can create custom commands/reusable methods and add it under support.
* **Video** : It captures the videos for cypress tests
* **Cypress.json** : We can override the default cypress configuration in this file & customize it. If it's blank then we are running with default configuration