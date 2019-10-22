A major change in version 4.0 is that we moved from Polymer to Stencil. In the new setup, we also use different name for the custom elements. And the way the styling generated is also changed.

See the codepen full example on how to run Corporate-ui 4.0 together with Corporate-ui 3.5.3: <br/>
https://codepen.io/corporate-ui/full/pXxGoZ

## Breaking changes

1. **Naming convention**

   In corporate-ui 4.0 the naming of custom elements has been changed:
   * c-corporate-header >> c-header
   * c-main-navigation >> c-navigation
   * c-main-content >> c-content
   * c-corporate-footer>> c-footer
   * c-social-media is deprecated, use c-icon instead to generate social media icons

   Check out all components in corporate-ui 4.0 [here](https://d1kybmg72qo0dt.cloudfront.net/build/global/branch/master/www/index.html?selectedKind=Info&selectedStory=Corporate%20UI&full=0&addons=0&stories=1&panelRight=0)

2. **Use Scania theme to implement Scania looks and feel**

   In the new version, set Scania theme in the c-theme component. Theme is available as a separate package you need to install in your project.

   `<c-theme name='scania' global='true'></c-theme>`

   *  [Scania theme repository](https://github.com/scania/scania-theme)
   *  [Scania theme on NPM](https://www.npmjs.com/package/scania-theme)

   In Corporate UI 4.x, the styling for Bootstrap classes is added gradually. Follow the latest update [here](https://github.com/scania/scania-theme/issues/66).

4. **Icon component**

   Icons are available as a component. **FontAwesome has been removed from Corporate UI and is replaced by a set of icons that can be used with c-icon components.** The icon library now contains a limited set of icons. More icons will be added to the collection in the future.

   Social media component has been deprecated. To use it in the footer, use c-icon instead.

   ```html
   <c-footer>
     <a href='/' slot='social-items'>
       <c-icon name='youtube'></c-icon>
     </a>
     <a href='/' slot='social-items'>
       <c-icon name='twitter'></c-icon>
     </a>
     <a href='/' target='_blank' slot='social-items'>
       <c-icon name='linkedin'></c-icon>
     </a>

     <a href='/cookies' slot='items'>Cookies</a>
     <a href='/contact-us' target='_blank' slot='items'>Contact us</a>
   </c-footer>
   ```

5. **Dealer header component**

   Dealer header is now available as a separate component. Previously, it was used as a variation in the c-corporate-header. See the example below to add dealer header in a page:
   ```html
   <c-dealer-header site-name='Bilmetro' short-name='Bilmetro' site-url='/' logo='https://scania.github.io/corporate-ui-docs/images/bilmetro-logo.png'>
     <a href='/' slot='items'>Configurator</a>
   </c-dealer-header>
   ```


## Known issues when using CUI 3.x together with CUI 4.0

1. **Bootstrap styles**

   In the new setup, you can enable Bootstrap 4 by setting global attribute to true in the c-theme component. 
  
   `<c-theme name='scania' global='true'></c-theme>`

   If you are still using Corporate UI 3.x and wants to add Corporate UI 4.x on top of it, you need to disable global attribute in order to not interfere with CUI 3.x styling.

   `<c-theme name='scania'></c-theme>`

2. **The use of c-main-navigation and c-header**

   It is important to use header and navigation with a same version. For example, if you use c-main-navigation from CUI 3.x then you need to use c-corporate-header from CUI 3.x as the header.<br>
- **Version 4.x:**
```html
<c-header site-name='Application' short-name='App'>
  <a href='/' slot='items'>global</a>
  <a href='/' slot='items'>scania</a>
</c-header>

<c-navigation>
  <a href='/home' slot='primary-items'>home</a>
  <a href='/about' slot='primary-items' active=''>about</a>

  <c-navigation slot='sub' target='/about' active=''>
    <a href='/about' slot='primary-items' active=''>About 1</a>
    <a href='/about2' slot='primary-items'>About 2</a>
  </c-navigation>
</c-navigation>
```
   - **Version 3.5.x**
```html
<c-corporate-header site-name="Application" short-name="My app" site-url="/">
  <nav-item location="#">Global</nav-item>
  <nav-item location="#">Scania</nav-item>
</c-corporate-header>

<c-main-content>
  <c-main-navigation>
    <primary-items>
      <nav-item location="#">Home</nav-item>
      <nav-item location="#">About</nav-item>
        <sub-navigation caption="About">
          <nav-item location="#">About 1</nav-item>
          <nav-item location="#">About 2</nav-item>
        </sub-navigation>
      </nav-item>
    </primary-items>
  </c-main-navigation>
</c-main-navigation>
```

3. **Internet Explorer**

   There are few styling issues in Internet Explorer when you run both Corporate UI 3.x and 4.x in one page.

