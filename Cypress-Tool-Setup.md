### Cypress Prerequisites
1. Install Node.js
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
npx cypress open






References:
* https://medium.com/geekculture/how-to-install-node-js-by-nvm-61addf4ab1ba
* https://medium.com/nerd-for-tech/automate-e2e-ui-tests-with-cypress-framework-afc46f59f2f4