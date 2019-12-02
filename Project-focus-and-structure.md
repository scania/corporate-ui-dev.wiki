Corporate-UI 4 Beta: [What's new?](https://github.com/scania/corporate-ui-dev/releases/)

### Focus area

Focus is right now set on getting a solid architecture in place. Any of the basic components that you'll be able to view in this repository is not finalized when it comes to design and CSS values.

### Purpose

Corporate UI is a library for using and building web components as custom elements. Custom elements enables developers to in a really easy way apply branding guidelines and apply interaction patterns without having to build them all from scratch.

### Tech stack

Corporate UI outputs browser native code such as JavaScript, CSS and HTML. Although, behind the scenes a variety of tools are used. The technical infrastructure currently includes; Bootstrap, Sass, StencilJS, Redux, TSX, Travis, NPM, Gulp, esLint, Prettier, Jest, Puppeteer, Webpack and Storybook.

### Testing

Testing the components is done using the Stencil testing setup that includes unit test and End-to-End test. Both tests use Jest as the JavaScript testing solution. The browser environment for end-to-end testing is done using Puppeteer.

To test locally:

`npm test`

## Project Structure
### Source files
You will get the following folders and files together with other configuration files when you clone corporate-ui-dev:
```html
corporate-ui-dev
└── src
     └── components
     └── helpers
            └── index.js
     └── components.scss
     └── global.spec.ts
     └── global.ts
     └── store.ts
```
* **components** - components scripts.
* **helpers** :
    - `index.js` - a helper to make it possible to import components in another project and enables the theme from the theme package when the store is ready.
* **components.scss** - global configuration for component's styling
* **global.spec.ts** - global configuration for unit test