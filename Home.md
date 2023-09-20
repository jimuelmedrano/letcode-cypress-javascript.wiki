# Useful Links for Learning Cypress
## Documentations
* Cypress Guide: https://docs.cypress.io/guides/getting-started/installing-cypress
* Folder Structure: https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests
* Elements: https://docs.cypress.io/guides/core-concepts/introduction-to-cypress#Querying-Elements
* Element Locators: https://www.browserstack.com/guide/find-html-element-using-cypress-locators
* Multiple Elements: https://webtips.dev/webtips/cypress/how-to-get-multiple-elements-in-cypress
* Get Text: https://medium.com/@anshita.bhasin/how-to-get-element-text-in-cypress-71c68814d20
* Element Enabled/Disabled: https://webtips.dev/webtips/cypress/check-if-buttons-are-disabled-in-cypress#
* Use xpath in cypress: https://www.npmjs.com/package/cypress-xpath
* Long press: https://docs.cypress.io/api/commands/trigger#Mouse-Events
* Select: https://docs.cypress.io/api/commands/select
* Alerts: https://testersdock.com/cypress-javascript-alert-confirm-prompt/

## Setup/Fixes
* Github action sample: https://github.com/cypress-io/cypress-example-kitchensink/actions
Note: For npm run build and start to run, add the following script inside package.json:
`"scripts": {
    "cypress:open": "npx cypress open",
    "build": "npm run lint",
    "start": "node ./scripts/start.js"
  }`



## Youtube Tutorials
* Cypress Complete Beginners Masterclass (Used as starting guide in this project): https://www.youtube.com/watch?v=tRI5ruE7yCA
* Testing JavaScript with Cypress – Full Course (Can be used as guide for cypress tests inside website code): https://www.youtube.com/watch?v=u8vMu7viCm8