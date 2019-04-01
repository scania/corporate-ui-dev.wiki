**Source files**

When you clone corporate-ui-dev you will get the following folders together with other project configuration files.

```html
corporate-ui-dev
├── public
├── src
└── utils
```

* **public** - contains configuration for storybook
* **src** - contains stencil components scripts and scss for the themes styling
* **utils** - contains three files: 
    - `define.js` - a helper to make it possible to import components as a module in another project
    - `storybook_template.js` - a set of functions to define storybook template setup (a copy from storybook core)
    - `themes.js` - a script to build the themes styling as the first step before component's compilation
 
