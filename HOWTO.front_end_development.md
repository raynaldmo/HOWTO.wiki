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

### Text Fonts
***
#### Generic & Font Families
* There are several _**Generic**_ font families ```serif```, ```sans-serif```, ```cursive```, ```monospace``` ```fantasy```
* Each Generic font family contains specific font families
* serif
  * Times New Roman, Georgia
* sans-serif
  * Helvetica, Verdana
* cursive
  * Brush Script, Mistral
* monospace
  * Courier New, Lucida Bright
* fantasy

##### Font Selection
* Three options
  * Browser default (used when no generic family or font family is specified)
    * In Chrome browser go to Settings -> Customize fonts
    * "Standard font" will be the default font used
  * Generic Family (```serif```, ```sans-serif``` etc.)
  * Font Family (```Times```, ```Verdana``` etc.)
* Font Family can be stored/retrieved from
  * User's computer
  * Web fonts (_Google Fonts_, _FontSquirrel_)
  * Specific server


#### Using & Importing Font Families

#### Font Properties

#### Font Shorthand

#### Google Fonts
* Add to Google Fonts to site/page
  * Navigate to [Google Fonts](https://fonts.google.com/)
  * Search for or select font
  * Click on red ```+``` sign to select the font
  * "Family Selected" window will appear at bottom of page
  * Open window to see instructions for adding font
  * Instructions will show HTML and CSS to add
  * See below example

```html
...
<link href="https://fonts.googleapis.com/css?family=Roboto+Mono" rel="stylesheet">
...
```

```css
body {
font-family: 'Roboto Mono', monospace;
}
```

#### FontSquirrel
* [FontSquirrel](https://www.fontsquirrel.com/)

### Icon Fonts
***
#### Font Awesome
* [Font Awesome](https://fontawesome.com/)  

#### Fontastic
* [Fontastic](http://fontastic.me/)  

##### Using Fontastic
* Go to https://app.fontastic.me/ and login
* By default the last created icon font set will be selected
  * For example _FEDFont_
* Click on Publish and scroll down to "ICONS REFERENCE" to see icons in the set
* Create new icon set
  * Use "Search icons..." box to find icons
  * Select icons
  * Click "Modify Font" to name icon set
  * Click Or Install Manually -> Download - This will download zip file
* Refer to ```front-end-development project``` for example usage  

### Favicon
```
...
<!-- Sample code -->
<link href="img/favicon.ico" rel="shortcut icon" type="image/x-icon">
<!-- Apple iOS icons -->
<!—- iPhone 57x57 -->
<link rel="apple-touch-icon" href="img/touch-icon-iphone.png"/>
<!—- iPad 72x72 -->
<link rel="apple-touch-icon" href="img/touch-icon-ipad.png" sizes="72x72"/>
<!—- iPhone Retina Display 114x114 -->
<link rel="apple-touch-icon" href="img/touch-icon-iphone-rd.png" sizes="114x114"/>
<!—- iPad Retina Display 144x144 -->
<link rel="apple-touch-icon" href="img/touch-icon-ipad-rd.png" sizes="144x144"/>
<link href="css/styles.css" rel="stylesheet"/>
...
```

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

#### Polyfills
* [Placeholders.js](https://jamesallardice.github.io/Placeholders.js/)  
* [Picturefill](http://scottjehl.github.io/picturefill/)  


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