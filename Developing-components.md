### Prerequisites

- Download and install node.js: https://nodejs.org/en/
  
  **NodeJS: use 8.15 or newer stable version of node**

- If you're behind a firewall, CONFIGURE THE PROXY

### Getting the code

- Clone the Corporate UI Dev repo and install package dependencies: 
```shell
git clone https://github.com/scania/corporate-ui-dev.git
cd path/to/corporate-ui-dev
npm i
```

### Sync with theme project

- Clone scania-theme repo and install package dependencies: 
```shell
git clone https://github.com/scania/scania-theme.git
cd /path/to/scania-theme
npm i
```
- Create a global symlink for `scania-theme` project. A symlink, short for symbolic link, is a shortcut that points to another directory or file on your syste. Go to scania-theme folder and do `npm link`
- Start the local scania-theme setup by running `npm start`
- Tell `corporate-ui-dev` to use the global symlink with `npm link scania-theme`

[Read more about Scania theme](https://github.com/scania/scania-theme)

```shell
cd /path/to/scania-theme
npm link
npm start

cd path/to/corporate-ui-dev
npm link scania-theme
npm start
```

### Running demo

- Start the local setup by running `npm start`
- Open your browser and go to [http://localhost:1337](http://localhost:1337)

### Running test

Testing the components is done using the Stencil testing setup that includes unit test and End-to-End test. To test locally run `npm test`