# Setup

1. Clone repo: https://github.com/ProTractorSoftvision/UI_Tests.git

2. Use npm to install Protractor globally with: `npm install -g protractor`

3. This will install two command line tools, protractor and webdriver-manager. Try running protractor --version to make sure it's working. The webdriver-manager is a helper tool to easily get an instance of a Selenium Server running. Use it to download the necessary binaries with: `webdriver-manager update`. Now start up a server with: `webdriver-manager start` . This will start up a Selenium Server and will output a bunch of info logs. Your Protractor test will send requests to this server to control a local browser. You can see information about the status of the server at http://localhost:4444/wd/hub.

4. Use npm to Install Jasmine data-providers with: `npm install jasmine-data-provider --save-dev` . This will install Jasmine Data Provider in your node_modules folder and in your package.json under devDependencies, making it available for use in your project


