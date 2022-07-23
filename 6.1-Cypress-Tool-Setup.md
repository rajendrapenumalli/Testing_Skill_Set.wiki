### About Cypress
* Cypress is a UI Test Automation Tool developed to write Javascript for authoring End-to-End tests, Integration tests, and Unit tests. While running your tests locally or in CI, Cypress provides a dashboard service that is quite handy. Build on top of the Mocha Framework.

### Features of Cypress
* Cypress network control.
* API testing capabilities.
* Time Travel
* Automatic waiting
* Real-Time Reloads
* Built-in parallelization and load balancing

### Limitations
* Javascript and typescript are currently supported. Other languages are not supported yet.
* Using multiple tabs for test execution.
* Tests are executed one browser at a time.
* Limited support with iframes. Cypress iframe plugin.

## Cypress Prerequisites

### Install Node.js
* curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
* nvm --version
* nvm list-remote # or nvm ls-remote
* nvm install <version> # like: 14.17.6
* nvm install --lts  or nvm install node
* nvm list # or nvm ls
* nvm use <version> // use the specific version
* nvm use --lts //use the LTS version
* nvm use node //use the latest version

### Installing Cypress: 
npm install cypress --save-dev
### Running Tests
npx cypress open    (From Cypress App)
### Running Tests
npx cypress run

### Directory Structure:

* /cypress - to hold all things Cypress i.e. tests, fixtures, page objects, utils, plugins, commands
*  |--> /fixtures - JSON files of common data objects needed in tests
*  |--> /tests - all of our tests, we would often create sub-folders per page/feature or even by group of tests
*  |--> /pages - page objects and each feature would often have its own sub-folder for the pages related to it
*  |--> /plugins - custom plugins to run in a Node server, each feature/page would have its own sub-folder for API teardown/setup
*  |--> /support - custom commands and types here
*  |--> /utils - extra utility files to be used throughout
*  |--> /config - environment configuration JSON files to extend/override the base cypress.json file - not all teams did this but it's another approach

### Writing a Test File
* touch {your_project}/cypress/tests/ex_spec.js


### References:
* https://medium.com/geekculture/how-to-install-node-js-by-nvm-61addf4ab1ba
* https://docs.cypress.io/guides/core-concepts/introduction-to-cypress#What-you-ll-learn
* https://medium.com/nerd-for-tech/automate-e2e-ui-tests-with-cypress-framework-afc46f59f2f4
* https://medium.com/tech-learn-share/getting-started-with-awesome-cypress-automation-framework-4b0240a73932

#### Test Apps
* http://uitestingplayground.com/
* https://www.demoblaze.com/index.html