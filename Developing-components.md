### Prerequisites

- Download and install node.js: https://nodejs.org/en/
  
  **NodeJS: use 8.15 or newer stable version of node**

- If you're behind a firewall, CONFIGURE THE PROXY

### Getting the code

- Clone the Corporate UI Dev repo and install package dependencies: 
```shell
git clone https://github.com/scania/corporate-ui-dev.git
cd corporate-ui-dev
npm i
```

- Clone scania theme and install all dependencies:
```shell
git clone https://github.com/scania/scania-theme.git
cd scania-theme
npm i
npm start
```

### Running demo and sync with theme project

1. Clone and install all dependencies from the [demo page](https://github.com/scania/corporate-ui-site)
```shell
git clone https://github.com/scania/corporate-ui-site.git
cd corporate-ui-site
npm i
```
2. Create npm links of **Corporate Ui** and **Scania theme**
```shell
cd ../corporate-ui-dev
npm link
cd ../scania-theme
npm link
```

3. Add links to **Corporate Ui** and **Scania theme**
```shell
cd corporate-ui-site
npm link corporate-ui-dev
npm link scania-theme
```

4. Start demo
```shell
npm start
```
Visit http://localhost:1337/corporate-ui-site/

### Running test

Testing the components is done using the Stencil testing setup that includes unit test and End-to-End test. To test locally run `npm test`