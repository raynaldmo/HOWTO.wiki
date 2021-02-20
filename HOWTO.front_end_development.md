## Front End Development
### Resources
* [The Most Detailed PSD to HTML Tutorial](https://1stwebdesigner.com/psd-to-html/amp/#psd-to-html)  

### Required Skills
* JavaScript (ES6)
  * ``let`` and ```const```
  * Closures
  * ES6 Classes
  * Prototypal Inheritance
  * Promises
  * Fetch API
  * Async Await
  * Arrow Functions
  * ES6 Modules
  * Template Strings
  * Spread Operator
* JQuery
* Git and GitHub (or BitBucket)
* Package Management
  * ``npm`` or ``yarn``
* Linux (command line)
* WebPack or Parcel
* CSS
  * Be able to build a layout (2-column, 3-column etc.)
  * Know how these properties work : ```display, position, z-index, flex, float```
* Know at least 1 JS Framework (component based)
  * React.js
  * Vue.js
  * etc.

### Optional Skills 
* SVG or Canvas
* Gulp or Grunt
* Service Workers
* Test Framework
  * Jasmine
  * Mocha
  * etc.
* Mobile Development
  * React Native

### Modular CSS
***
#### BEM ([Block, Element, Modifier](https://en.bem.info/methodology/))
* [BEM For Beginners: Why You Need BEM](https://www.smashingmagazine.com/2018/06/bem-for-beginners/)

#### SMACSS
* Class Naming (TBD)

### CSS Pre-processing
***
* Sass

### Responsive Design
***

### Accessibility
***
* ARIA

SVG
***

Canvas
****

### JavaScript Libraries
***
* ```<select>``` box styling and functionality
  * [Selectize.js](https://selectize.github.io/selectize.js/)  
  * [Chosen](https://harvesthq.github.io/chosen/)  
* Flexslider - responsive jQuery based slider
  * [FlexSlider](https://woocommerce.com/flexslider/)  
  * [FlexSlider2](http://flexslider.woothemes.com/thumbnail-slider.html)  

### JavaScript Polyfills
* Whenever there is some HTML or CSS that's not supported across all browsers and/or versions
  there is usually a _Polyfill_ available to add support
#### IE Polyfills
* ```HTML5shiv``` is a Javscript workaround to provide support for the new HTML5 elements in IE 6-8
* ```Respond.js``` is a fast polyfill for min/max-width CSS3 Media Queries for IE 6-8
```
<head>
...
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
...
<!--[if lt IE 9]>
      <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
      <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
    <![endif]-->
...
</head>
```
#### Other Polyfills
* [Placeholders.js](https://jamesallardice.github.io/Placeholders.js/)  
* [Picturefill](http://scottjehl.github.io/picturefill/)  
* Use [Modernizr](https://modernizr.com/)

### Automation Tools
***
* Grunt
* Gulp

### Performance
***

### Tools
***
* Use MAC built in screen capture tool to measure width and height of elements, margins, 
  spacing etc.
  * Cmd-Shift-3 - take screen-shot of entire screen and copy .png to Desktop
  * Cmd-Shift-4 - select and copy to Desktop
  * Cmd-Ctl-Shift-4 - select and copy to Clipboard
* Use MAC SIP color-picker tool to select colors on mockup and convert to hex code.

### Workflow (in Progress)
***
* **General Notes**
  * Rely on Google search to help resolve issues
* **Designer Deliverables**
  * Full page mockups (set of PhotoShop or PDF documents)
  * Page(s) with typography examples - headings, paragraphs etc.
  * Page(s) with UI elements - links, buttons etc.
  * Color palette
* **Review Mockup**
  * When looking at a mockup, go through the exercise of putting
    boxes around sections of the mockup - this is a good way to visualize
    the various elements that will be needed.
  * Try to break down the boxes into their smallest component
  * This is called an _atomic or component based approach_
* _Write HTML (with no styling)_
* Create ```sass/``` and ```sass/components/``` directory
* Create ```styles.scss``` and Sass partials (```_base.scss```, ```_variables.scss```, ```_functions.scss``` etc)
* Review color palette and assign colors to variables.
* Style Layout (pass #1)
* Start at top of page (header) and work down
* Style topography, colors, spacing
* For each component:
  * Identify header(s)
  * Style headers with font and typography that matches design mockup
  * Use screen capture tool for measurement and SIP for color matching
  * Use SMACSS style class names for styling
* For each component:
  * Style remaining text (paragraphs etc.) - concentrating on typography