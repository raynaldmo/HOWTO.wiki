Table of Contents  
=================  
   * [Drupal 8 Theming](#drupal-8-theming)  
   * [Courses & Resources](#courses)
   * [How to Bootstrap](#bootstrap)  
   * [What is a Theme ?](#what-is-a-theme-)  
   * [Theme Types](#theme-types)  
      * [Core Themes](#core-themes)  
      * [Contributed Standard Themes](#contributed-standard-themes)  
      * [Contributed Starter and Base Themes](#contributed-starter-and-base-themes)  
      * [Custom Themes](#custom-themes)  
      * [Contributed Administration Themes](#contributed-administration-themes)  
      * [Premium Themes](#premium-themes)  
   * [Theme Administration](#theme-administration)  
   * [Theme System Overview](#theme-system-overview)  
   * [Theme Components](#theme-components)  
      * [Theme Files](#theme-files)  
      * [Regions](#regions)  
      * [TWIG Templates](#twig-templates)  
      * [Regions and Templates](#regions-and-templates)  
      * [TWIG Template Overrides](#twig-template-overrides)  
      * [Preprocess Functions](#preprocess-functions)  
         * [Example Preprocess Functions](#example-preprocess-functions)  
      * [Theme Hook Suggestions](#theme-hook-suggestions)  
         * [Example Theme Hook Suggestions](#example-theme-hook-suggestions)  
      * [Theme Settings](#theme-settings)  
      * [Color Module](#color-module)  
   * [Theming Views](#theming-views)  
      * [View Structure Diagram](#view-structure-diagram)  
      * [Views Template Hierarchy](#views-template-hierarchy)  
         * [Template Suggestions (outermost view template)](#template-suggestions-outermost-view-template)  
   * [Page Construction](#page-construction)  
      * [Home / Front Page](#home--front-page)  
      * [Content Page](#content-page)  
      * [View Page](#view-page)  
      * [Contact Page](#contact-page)  
      * [Search Page](#search-page)  
      * [Webform](#webform)  
   * [Theme Development Setup](#theme-development-setup)  
      * [Set up local develop environment](#set-up-local-develop-environment)  
      * [Use Twig dump() to show variables](#use-twig-dump-to-show-variables)  
   * [Creating Themes](#creating-themes)  
      * [Starter Theme](#starter-theme)  
      * [Sub-Theme](#sub-theme)  
      * [Design Mockup Review](#design-mockup-review)  
      * [Starter Theme Implementation](#starter-theme-implementation)  
      * [Sub-Theme Implementation](#sub-theme-implementation)  
         * [Example Design Mockup Review and Sub-Theme Implementation (<em><strong>eg</strong></em> theme)](#example-design-mockup-review-and-sub-theme-implementation-eg-theme)  

# Drupal 8 Theming
* [Theming Drupal](https://www.drupal.org/docs/theming-drupal)
* [Getting Started with Bootstrap in Drupal 8](https://www.webwash.net/getting-started-bootstrap-drupal-8/) 
* [Styling the WYSIWYG Editor in Drupal 8](https://www.lullabot.com/articles/styling-the-wysiwyg-editor-in-drupal-8?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171116)  
* [How to Use Google Webfonts in Your Drupal 8 Site](https://www.ostraining.com/blog/drupal/google-webfonts/)

# Courses & Resources
* [Drupal Book](https://selwynpolit.github.io/d9book/)
* [Anatomy of a Drupal 8 Theme](https://sarahcodes.medium.com/anatomy-of-a-drupal-8-theme-fc95874fa99a)
* [Practical Drupal Theming](https://drupalizeme.thinkific.com/courses/practical-drupal-theming?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_477_03_11_2021)
* [Drupal Theming Do's and Don'ts](https://evolvingweb.com/blog/drupal-theming-dos-and-donts)
* [Changes in How We Approach Theming in Drupal](https://drupalize.me/blog/changes-how-we-approach-theming-drupal)

# Bootstrap
* [How to Bootstrap](http://bootstrap.themes.guide/how-to.html)
# Useful Modules
* [Fences](https://www.drupal.org/project/fences)
* [Twig Debugger](https://www.drupal.org/project/twig_debugger)
* [Twig Tweak](https://www.drupal.org/project/twig_tweak)
* [Bamboo Twig](https://www.drupal.org/project/bamboo_twig)
* [Twig Template Suggester](https://www.drupal.org/project/twigsuggest)
  * Note: When using this module, so far, I didn't find the additional template suggestions that useful
* [Image URL Formatter](https://www.drupal.org/project/image_url_formatter)
* [Formdazzle!](https://www.drupal.org/project/formdazzle)
  * Creates template file suggestions (much more than that provided by Drupal core) for forms and form elements 
  * _**Very useful for theming**_
* [Twig - Remove HTML comments](https://www.drupal.org/project/twig_remove_html_comments)
# What is a Theme ?
* Presentational layer to content
* Consists of HTML markup, CSS JavaScript and assets (images, video, audio)

# Theme Types
## Core Themes
* Drupal core comes with a few themes. These are suitable for very basic sites
* Bartik
  * Integrates with color module to provide COLOR SCHEME page/selection
  * Good example of how to create a custom theme
  * Implements responsive features
* Classy
  * _TBD_
* Stark

## Contributed Standard Themes
* [Top 10 Free Drupal Themes](https://www.vardot.com/blog/top-10-free-drupal-themes)  
* [HTML5 UP - HTML5 site templates](https://html5up.net/)
* These are free themes that have been contributed by the Drupal community

## Contributed Starter and Base Themes
* [Bootstrap 3](https://www.drupal.org/project/bootstrap)
  * Requires these downloads also
    * [bootstrap-sass](https://github.com/twbs/bootstrap-sass)
    * [drupal-bootstrap-styles](https://github.com/unicorn-fail/drupal-bootstrap-styles)
* [Adaptive Theme 2.0](https://www.drupal.org/project/at_theme)
* [Omega 5](https://www.drupal.org/project/omega)
* [FortyTwo](https://www.drupal.org/project/fortytwo)
* [LightShip - A Smaller-stack Drupal 8 Starter Theme](https://devcollaborative.com/blog/lightship-smaller-stack-drupal-8-starter-theme)
* These are contributed themes designed to be used as a starting point for a custom subtheme

## Custom Themes
* Custom themes are created as a subtheme of a _Starter_ or _Base_ theme
* Most sites use a custom theme to create a custom look and feel

## Contributed Administration Themes
* [Adminimal - Responsive Administration Theme](https://www.drupal.org/project/adminimal_theme)
* Themes that are displayed only in administration sections of a site

## Premium Themes
* Pre-made themes available for purchase

# Theme Administration
* _TBD_
* Installing new themes
* Appearance Settings etc.
* Logo, favicon etc.

# Theme System Overview
* [Theme System Overview](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Render%21theme.api.php/group/themeable/9.4.x)
* [Theming Drupal](https://www.drupal.org/docs/8/theming)  
* [CSS File Organization](https://www.drupal.org/docs/develop/standards/css/css-file-organization-for-drupal-8)
* [Managing CSS and JavaScript files in Drupal 8 with Libraries](https://ffwagency.com/insights/blog/managing-css-and-javascript-files-drupal-8-libraries)
* [Lullabot | Drupal 8 Theming Fundamentals](https://www.lullabot.com/articles/drupal-8-theming-fundamentals-part-1)

# Theme Components
* ```THEME.info.yml``` file
* ```THEME.libraries.yml``` file
*  CSS, JS and media (image, video, audio) files
* ```THEME.theme``` file
* TWIG Template files (```page.html.twig``` etc)
* _Regions_

## Theme Files
* ```THEME.info.yml```
* Located in theme _root_ directory
* Provides metadata (name, type, base theme etc.) for theme  
* ```libraries``` key is used to specify CSS and JS files to load 

```yaml
# THEME.info.yml file
name: Example
description: 'An Example theme.'
type: theme
package: Custom
base theme: classy
core: 8.x

libraries:
  - example/global-styling

regions:
  header: Header
  primary_menu: 'Primary menu'
  secondary_menu: 'Secondary menu'
  page_top: 'Page top'
  page_bottom: 'Page bottom'
  highlighted: Highlighted
  breadcrumb: Breadcrumb
  content: Content
  sidebar_first: 'Sidebar first'
  sidebar_second: 'Sidebar second'
  footer: 'Footer'
```
* ```THEME.libraries.yml```
  * Used to specify location of CSS and JS files
* CSS, JS and media files (non-Drupal specific)
  * CSS files  (in css directory)
  * JavaScript files (in js directory)
  * Image files (in images directory)
  * Drupal provides assets like ```jQuery``` in ```core/assets/vendor/``` directory
* ```THEME.theme``` file
  * Each theme can have one ```THEME.theme``` file
  * Contains theme specific PHP functions, _**Preprocess functions**_ and _**Hooks**_
    * All can be used to over-ride core functionality
  * Replaces ```template.php``` in previous Drupal versions
  * Can be used to manipulate dynamic content of template files
* TWIG template files (```*.html.twig```)
  * Located in theme ```templates``` directory
  * Provides the layout and HTML markup of your theme
  * Consists of HTML and TWIG template syntax for dynamic elements
* ```THEME.breakpoints.yml``` file
  * Used to add media queries for different viewports (mobile, tablet, desktop) etc.
* When using breakpoints optionally setup Responsive Images support
  * Enable Core / Responsive Image module 
  * Go to ```admin/config/media/responsive-image-style``` to configure Image styles
  * Labels will be those defined in ```THEME.breakpoints.yml``` file

## Regions
* Regions (Header, Main Menu, Status, Content, Left Sidebar, Right Sidebar, Footer etc.) 
_**are areas of a page into which content can be placed**_
  * Regions are defined in a theme's ```THEME.info.yml``` file
* Content is assigned to regions via content _Blocks_ 
* _**Blocks contain individual pieces of a site’s content**_
* Block examples:
  * Site Branding (logo, site name)
  * Main navigation
  * Search form
  * User account form / status
  * Page title
  * Main page content
  * Footer menu
  * Custom view
  * Custom content
  * Custom block
  * etc.
* Content can then be displayed via various Display / View Modes and _Content Layout modules_
  * Example Content Layout modules are _**Layout Builder**_, _**Display Suite**_, _**Panels**_
* Themes define regions in the ```THEME.info.yml``` file
* Sample set of regions
  * _Note:_ ```page_top``` and ```page_bottom``` don't appear in Block layout page (```admin/structure/block```)
but are required
```
regions:
  header: Header
  content: Content
  sidebar_first: Sidebar First
  footer: Footer
  page_top: Page top
  page_bottom: Page bottom
```
* Regions give your site layout, and your markup its structure
* Drupal assigns default regions for a theme if none are defined in ```THEME.info.yml```
* If any region is defined in ```THEME.info.yml``` all desired regions must be defined

## TWIG Templates
* [Drupal.org | Twig in Drupal](https://www.drupal.org/docs/theming-drupal/twig-in-drupal)
* [Twig for Drupal 8 Development](https://www.electriccitizen.com/citizen-blog/twig-drupal-8-development-twig-templating-part-1-2)
* [An Introduction to Twig in Drupal 8 Themes](https://www.ostraining.com/blog/drupal/twig/)
* Template files ```(*.html.twig)``` are responsible for the HTML markup of every page generated 
* _**Twig templates**_ are composed of standard HTML markup and Twig tags and tokens
* Tags and tokens work to represent dynamic content (from database or other source) that will be substituted into the HTML markup

## Twig Related Modules
* [Twig Field Value](https://www.drupal.org/project/twig_field_value)
* [Twig Tweak](https://www.drupal.org/project/twig_tweak)
* [Extra Image Field Classes](https://www.drupal.org/project/extra_image_field_classes)
* [Link class](https://www.drupal.org/project/link_class)
* [Twig Debugger](https://www.drupal.org/project/twig_debugger)

## Twig HOWTOs
* [Drupal Core Custom Twig Functions](https://www.drupal.org/docs/theming-drupal/twig-in-drupal/functions-in-twig-templates#s-linktext-uri-attributes)
* [How do you add a class to a Twig template in Drupal 8?](https://befused.com/drupal/twig-addclass)
* [Change a normal submit 'input' type to 'button' type with button tag](https://drupal.stackexchange.com/questions/226491/change-a-normal-submit-input-type-to-button-type-with-button-tag)
* [How do I write a template file for a specific input field?](https://drupal.stackexchange.com/questions/237461/how-do-i-write-a-template-file-for-a-specific-input-field)
* [Getting Drupal 8 Field Values in Twig](https://sarahcodes.medium.com/getting-drupal-8-field-values-in-twig-22b80cb609bd)
* [How to get the valid URL of a Link field from within a Twig template](https://drupal.stackexchange.com/questions/199262/how-to-get-the-valid-url-of-a-link-field-from-within-a-twig-template/247807#247807)
* [Get Media Image URL in a Custom Block Twig Template - Drupal 8](https://createdbycocoon.com/knowledge/get-media-image-url-custom-block-twig-template-drupal-8)
* [Get image URL from media field in twig](https://gbyte.dev/blog/get-image-url-from-media-field-twig)
* [How to add a class to the image tag](https://drupal.stackexchange.com/questions/263713/how-to-add-a-class-to-the-image-tag)
* [Setting element of an array using Twig merge filter](https://stackoverflow.com/questions/9432534/setting-element-of-array-from-twig)
## Twig Tweak HOWTOs
* [Twig Tweak Cheatsheet (3.x)](https://git.drupalcode.org/project/twig_tweak/-/blob/3.x/docs/cheat-sheet.md)
* Get image URI, URL, Render image
```
{# Twig Tweak file_uri filter #}
{% set image_uri = 
   paragraph.field_image|file_uri // also node.field_image works
%}
{% if image_uri is not empty %}
  {# Use Twig Tweak image_style filter to get url #}
  {% set image_url = 
   image_uri|image_style('image_style_machine_name')
  %}
{% endif %}
{% if image_uri is not empty %}
  {# Use Twig Tweak to render image #}
  {{ drupal_image(image_uri, 'image_style_machine_name') }} // 
{% endif %

```
## Twig Debugging
* [Debugging Twig templates](https://www.drupal.org/docs/theming-drupal/twig-in-drupal/debugging-twig-templates)
* With Devel module and Xdebug enabled  place ```{{ devel_breakpoint() }}``` in Twig template

## Regions and Templates
* Core TWIG template files are located at: 
  * ```core/modules/system/templates```
  * ```core/modules/node/templates```
  * ```core/modules/comment/templates```
  * ```core/modules/block/templates```

![](https://www.safaribooksonline.com/library/view/drupal-8-theming/9781782168737/graphics/B00672_03_01.jpg)  

* HTML wrapper ```(html.html.twig)```
  * Contains the top-level HTML markup, including title, metadata, style sheets, and scripts
* Page wrapper ```(page.html.twig)```
  * Contains the content generally found between the body tags of an HTML document
* Header ```(region.html.twig)```
  * Maps to _Header_ region
  * Contains header content of web page
  * Can be part of the ```page.html.twig``` template or in a region specified within ```THEME.info.yml```
* Content
  * Maps to _Content_ region
  * Generally contains main page content
  * Can consist of multiple sub-content regions, such as nodes and comments
  * Nodes and comments each have their own respective templates ```node.html.twig``` and ```comment.html.twig```
* Sidebar
  * Maps to _Sidebar_ regions
  * Contains blocks of content
  * Blocks are either created by the end user or by Drupal itself
  * Content within blocks generally reside within ```block.html.twig```
* Footer
  * Maps to _Footer_ region 
  * Contains HTML content as well as blocks of content

## TWIG Template Overrides
* Any existing template can be over-ridden
* Inspect content and see which template is being used
* Copy (and optionally rename) template to ```THEME/templates``` folder
* Modify template per design requirements

## Theme Hooks
* [theme.api.php](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Render%21theme.api.php/9.4.x) defines all core theme related _**Hooks**_
* [How to use Hooks for building Drupal 8 themes](https://www.hook42.com/blog/how-use-hooks-building-drupal-8-themes)
* [Adding helpful CSS classes to elements in Drupal 9 themes](https://sarahcodes.medium.com/adding-helpful-css-classes-to-elements-in-drupal-9-themes-1f38e8fe65b4)
* [Updating deprecated db_insert(), db_query(), db_select() calls in Drupal 8](https://www.palantir.net/rector/updating-deprecated-dbinsert-dbquery-dbselect-calls-drupal-8)
* Add hooks in ```THEME.theme``` file

### Preprocess Functions
* [Preprocessing and modifying attributes in a .theme file](https://www.drupal.org/docs/8/theming-drupal-8/modifying-attributes-in-a-theme-file)
* A preprocess function is an implementation of ```hook_preprocess_HOOK```
* TWIG template files use variables to output data retrieved from the database
* Preprocess functions are _**very useful**_ as they can be used to create or modify variables and/or render arrays  
before they’re passed to a TWIG template
* A core set of preprocess functions are defined in ```web/core/includes/theme.inc``` 
  * ```template_preprocess_html``` - creates variables for ```html.html.twig``` template
  * ```template_preprocess_page``` - creates variables for ```page.html.twig``` template
  * ```template_preprocess_node``` - creates variables for ```node.html.twig``` template
* Themes and modules can implement ```hook_preprocess_HOOK``` preprocess functions to add to or override the core  
```template_preprocess_HOOK_NAME``` preprocess functions
  *  Examples: ```THEME_preprocess_page```, ```MODULE_preprocess_page```
* Modules that define a theme hook (via ```hook_theme```) can implement ```template_preprocess_HOOK_NAME```
* ```template_preprocess_HOOK_NAME``` hooks fire _BEFORE_ ```hook_preprocess_HOOK``` hooks

### Example Preprocess Functions
```
// file: THEME.theme
<?php
use Drupal\Component\Render\FormattableMarkup;
use Drupal\Core\Form\FormStateInterface;

/**
 * Implements hook_preprocess_page()
 */
function THEME_preprocess_page(&$variables) {
    // Add container class to page.html.twig template
    $variables['attributes']['class'][] = 'container';
}

/**
 * Implements hook_preprocess_block().
 */
function THEME_preprocess_block(&$variables) {
  // Add layout class to Featured Blocks
  $featured = array('block-customblockone','block-customblocktwo','block-customblockthree');
  $id = $variables['attributes']['id'];

  // If block id matches list - add class
  if(in_array($id, $featured)) {
    $variables['attributes']['class'][] = 'col-md-4';
  }

}
/**
 * Implements hook_preprocess_field().
 */
function THEME_preprocess_field__block_content__hero(&$variables) {
   $variables['my_date'] = '<h3>'. date("Y-m-d") . '</h3>';
}

/**
 * Implements hook_preprocess_field().
 */
function THEME_preprocess_field__block_content__field_learn_more__hero(&$vars) {
  // <p><a class="btn btn-primary btn-lg" href="#" role="button">Learn more &gt;&gt;</a></p>

  $vars['items'][0]['content']['#options']['attributes']['class'][] = 'btn btn-primary btn-lg';
  $vars['items'][0]['content']['#options']['attributes']['role'] = 'button';
  $title = $vars['items'][0]['content']['#title'];
  $title = new FormattableMarkup(
    '@title&nbsp;&nbsp;<span style="font-size:0.7em;" class="glyphicon glyphicon-forward" aria-hidden="true"></span>', [
    '@title' => $title,
  ]);

  $vars['items'][0]['content']['#title'] = $title;
}

/**
 * Implements hook_preprocess_node().
 */
function THEME_preprocess_node(&$variables) {
  // Get the node's content type
  $type = $variables['node']->getType();

  // Get its view mode
  $mode = $variables['view_mode'];

  // Make sure we have a class array
  if (!isset($variables['attributes']['class'])) {
    $variables['attributes']['class'] = [];
  }

  // Add our classes
  $variables['attributes']['class'][] = 'node--type-' . $type; // ex: node--type-article
  $variables['attributes']['class'][] = 'node--mode-' . $mode; // ex: node--mode-teaser
  $variables['attributes']['class'][] = 'node--type-' . $type . '--mode-' . $mode; // ex: node--type-article--mode-teaser
}

/**
 * Implements template_preprocess_image
 */
function THEME_preprocess_image(&$variables) {
  // Add class to <img> tag based on the image style
  // Check the image style.
  if ($variables['style_name'] == 'blog_image') {
    // Set class.
    $variables['attributes']['class'][] = 'img-fluid';
  }
}
```
### Other Example Hooks
* See ```*.api.php``` for all core and module defined hooks
* For example, see [form.api.php](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Form%21form.api.php/9.4.x) for all form related hooks
```
/**
 * Implements hook_form_FORM_ID_alter
 */
function THEME_form_user_register_form_alter(&$form, FormStateInterface $form_state, $form_id) {
  // Add alterations specific to the user registration form
  // FORM_ID is the CSS id of the form
  // In this example id = user-registration-form
  // In the function name convert "-" (hyphens) in form id to "_"  (underscores)
}

/**
 * Implements hook_form_alter().
 */
function THEME_form_alter(&$form, FormStateInterface $form_state, $form_id) {
  if ($form_id == 'user_register_form') {
    // Modify form
  }
}
```

### Theme Hook Suggestions
* [How to Craft Custom Theme Hook Suggestions & Templates](https://www.dannyenglander.com/blog/drupal-8-theming-tutorial-how-craft-custom-theme-hook-suggestions-and-templates/)
* [Drupal 8 - Understanding theme preprocess hook and suggestions](https://scriptun.com/drupal-8/understanding-theme-preprocess-hook-and-suggestions)
  * [function hook_theme_suggestions_HOOK_alter](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!theme.api.php/function/hook_theme_suggestions_HOOK_alter/9.2.x)
* [Twig template no file name suggestions](https://www.drupal.org/forum/support/theme-development/2019-06-06/twig-template-no-file-name-suggestions)
* [Template suggestions for views exposed form](https://drupal.stackexchange.com/questions/290165/more-template-suggestion-for-views-exposed-form)
* [Custom Theme Suggestion not recognized](https://www.drupal.org/forum/support/theme-development/2017-04-12/custom-theme-suggestion-not-recognised)
  * _See comment regarding dashes in the template name should be replaced with underscores_
* When determining which template file to use to theme an element, Drupal uses a list of theme hook suggestions
* Theme hook preprocess functions are used to specify the template file to be used for a component (region, container, block etc.) or  
element (node, field, image, link form etc.)
* Use one of the following preprocess functions to specify the template file
  * ```hook_theme_suggestions_HOOK_alter(array &$suggestions, array $variables)```
  * ```hook_theme_suggestions_HOOK(array $variables)```
  * ```hook_theme_suggestions_alter(array &$suggestions, array $variables, $hook)```

### Example Theme Hook Suggestions
```
/**
 * Implements hook_theme_suggestions_HOOK_alter
 */
function THEME_theme_suggestions_container_alter(&$suggestions, $vars) {
  $element = $vars['element'];
  if (isset($element['#type'])) {
    if ( $element['#type'] == 'webform_actions' &&  $element['#webform'] == 'newsletter_signup') {
      // container--webform-actions-newsletter-signup.html.twig
      $suggestions[] = 'container__' . $element['#type'] . '_' . $element['#webform'];
    }
  }
}

/**
 * Implements hook_theme_suggestions_HOOK_alter
 */
function THEME_theme_suggestions_input_alter(&$suggestions, $vars) {
  $element = $vars['element'];
  // Newsletter submit button
  if (isset($element['#attributes']['data-twig-suggestion'])) {
    // input--submit--webform-newsletter-submit.html.twig
    $suggestions[] = 'input__' . $element['#type'] . '__' . $element['#attributes']['data-twig-suggestion'];
  }

  // Search form input field in Header
  if ($element['#attributes']['name'] == 'search_api_fulltext') {
    //  input--textfield--search-api-fulltext.html.twig
    $suggestions[] = 'input__' . $element['#type'] . '__' . $element['#attributes']['name'];
  }
}

function THEME_theme_suggestions_image_alter(&$suggestions, $vars) {
  dsm($vars);
}

```
## Theme Settings
* [Drupal.org | Creating advanced theme settings](https://www.drupal.org/docs/8/theming-drupal-8/creating-advanced-theme-settings)
* [Using custom theme settings in templates in Drupal 8](https://sarahcodes.medium.com/using-custom-theme-settings-in-templates-in-drupal-8-925391b8cff1)
## Color Module 
* [Integrating The Color Module Into Your Drupal 8 Theme](https://medium.codekoalas.com/integrating-the-color-module-into-your-drupal-8-theme-5e9b32db690d)
# Theming Paragraphs
* [Drupal 8 Architecture: How to Get a Value from a Paragraph's Parent Entity](https://www.dannyenglander.com/blog/drupal-8-architecture-how-to-get-a-value-from-a-paragraphs-parent-entity/)
* [Drupal 8 pass variable from parent paragraph to child paragrap in a twig file](https://stackoverflow.com/questions/52746821/drupal-8-pass-variable-from-parent-paragraph-to-child-paragrap-in-a-twig-file)
# Theming Views
* [Twig Template naming conventions](https://www.drupal.org/node/2354645)
  * See section on Views
* [Drupalize.me | Overview: Theming Views](https://drupalize.me/tutorial/overview-theming-views?p=2670)
* [Template suggestions for views exposed form](https://drupal.stackexchange.com/questions/290165/more-template-suggestion-for-views-exposed-form)
## Theming Views Fields
* [Get field values in views-views-unformatted--view-machine-name.html.twig](https://drupal.stackexchange.com/questions/208201/how-to-get-each-field-value-in-views-views-unformatted-view-machine-name-html-t)
* [Get Views field value in Twig template](https://drupal.stackexchange.com/questions/202885/get-views-field-value-in-twig-template)
* [Print field content as div attribute in views template](https://drupal.stackexchange.com/questions/220643/print-field-content-as-div-attribute-in-views-template)
* [Getting a field value from a view](https://drupal.stackexchange.com/questions/296787/getting-a-field-value-from-a-view)

## View Structure Diagram  
![View Structure Diagram](https://static.packt-cdn.com/products/9781785886966/graphics/B05223_10_01.jpg)
* Views will most likely need custom styling
* Three ways to approach this
  * Use the Drupal Views UI
    * Remove default classes
    * Add your own custom classes
    * Add basic styling to field output
    * Rewrite field output (with custom markup)
  * Modify existing views template files
  * Create your own template files specific to your view

## Views Template Hierarchy
* Example for Table Display format
```
html.html.twig
  page.html.twig
    block.html.twig
      views-view.html.twig
        form.html.twig
          views-exposed-form.html.twig
            form-element.html.twig
              form-element-label.html.twig
              input.html.twig
            form-element.html.twig
              form-element-label.html.twig
              input.html.twig
            container.html.twig
              input.html.twig
        views-view-table.html.twig
          views-view-fields.html.twig
            views-view-field.html.twig
            views-view-field.html.twig
            views-view-field.html.twig
        pager.html.twig
        container.html.twig
          views-view.html.twig
```
## Template Name Example
* For a view named "Features"
* Main view template - ```views-view--features.html.twig```
* Template for unformatted rows display - ```views-view-unformatted--features.html.twig```
* Template to display all the fields in a row - ```views-view-fields--features.html.twig```
* Can also use ```hook_theme_suggestions_HOOK``` or ```hook_theme_suggestions_HOOK_alter``` to customize  
views template file name

# Page Construction
## Home / Front Page
* By default:
  * Site's home page is set to ```http(s)://<site-name>/node```
    * Set in ```admin/config/system/site-information```
  * Home page by default points to _Frontpage_ view - ```admin/structure/views/view/frontpage```
  * Template ```page--front.html.twig``` is normally used to render home page and renders  
   _Frontpage_ view
  * This view is rendered via Content region (```page.content```) -> _Main page content_ block
* In a lot of cases though ```page--front.html.twig``` is constructed to not render  _Frontpage_ view  
but instead renders selected regions (and the assigned blocks) 
* Main content region ```page.content``` and its blocks may not necessarily be rendered

## Content Page
* Pages that display a content type (_Article_ content, _Page_ content, other content types)
* _Page_ template ```page.html.twig``` is used by default
* _Node_ template is used
  * ```node.html.twig```
  * ```node--page.html.twig```
  * etc
* Node content is rendered via Content region (```page.content```) -> _Main page content_ block
* Other regions (and their assigned blocks) can also be added

## View Page
* Page created from a view
* _Page_ template ```page.html.twig``` is used by default
* _View_ template (```views-view.html.twig```)  along with a  _Node _template is used
* View content is rendered via Content region (```page.content```) -> _Main page content_ block
* Other regions (and their assigned blocks) can also be added

## Contact Page
* Applies if using core Contact Form module (```admin/structure/contact```)
* _Page_ template ```page.html.twig``` is used by default
* Template ```core/modules/system/templates/form.html.twig``` is used by default to render contact form
* Form content is rendered via Content region (```page.content```) -> _Main page content_ block
* Other regions (and their assigned blocks) can also be added

## Search Page
* _Page_ template ```page.html.twig``` is used by default
* Templates ```core/modules/system/templates/form.html.twig``` and ```core/modules/system/templates/item-list.html.twig```  
are used by default

## Webform

# Theme Development Setup
* [Debugging compiled Twig templates](https://www.drupal.org/docs/theming-drupal/twig-in-drupal/debugging-compiled-twig-templates)

## Set up local develop environment
* Local environment should be setup to:
  * Disable CSS/JS aggregation
  * Disable render and page cache
  * Enable Twig debugging
* Copy ```sites/example.settings.local.php``` to ```sites/default/settings.local.php```
* In ```sites/default/settings.php```, enable the following lines:

```
if (file_exists($app_root . '/' . $site_path . '/settings.local.php')) {
   include $app_root . '/' . $site_path . '/settings.local.php';
}
```
* In ```sites/default/settings.local.php```, configure the following:

```
/**
 * Disable CSS and JS aggregation.
 */
$config['system.performance']['css']['preprocess'] = TRUE;
$config['system.performance']['js']['preprocess'] = TRUE;
...

/**
 * Disable the render cache (this includes the page cache).
 */
$settings['cache']['bins']['render'] = 'cache.backend.null';
...

/**
 * Disable Dynamic Page Cache.
 */
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';

/**
 * Allow test modules and themes to be installed.
 */
$settings['extension_discovery_scan_tests'] = FALSE;
```
* At this point all site accesses will grab new copy of all files 
  * No need to clear Drupal cache to see changes
  * In some instances may need to navigate to ```core/rebuild.php``` to fix some issues

* In ```sites/development.services.yml``` add ```twig.config``` parameters to enable TWIG debugging
```
parameters:
  http.response.debug_cacheability_headers: true
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory
```
* Clear/rebuild cache
```
drush cr all
```
## Use Twig ```dump()``` or ```dsm()``` to show variables
* Note: Using ```dump()``` causes WSOD, ```dsm()``` works fines
```
{{ dump(content)}}
{{ dsm(content)}}
```

# Creating Themes
* There a two approaches to creating themes
  * Starter Theme
  * Sub-Theme

## Starter Theme
* Useful for Leveraging a CSS framework like Bootstrap
* No base theme is used
* In ```THEME.info.yml``` set base theme to ```false```
```
...
base theme: false
...
```
* This allows full control over theme assets (CSS, JS) and Twig templates
* Removes need to override any existing markup (TWIG template files) from a base theme

## Sub-Theme
* [Creating sub-themes](https://www.drupal.org/docs/theming-drupal/creating-sub-themes)
* [Sub-Theme inheritance](https://www.drupal.org/docs/theming-drupal/sub-theme-inheritance)
* [subtheme.theme file not loading](https://drupal.stackexchange.com/questions/251049/local-dev-subtheme-theme-file-not-loading/294746)
* [How to create a subtheme in Drupal 8 or 9](https://www.youtube.com/watch?v=hPXUn_D2-lE)
* [How to Create a Bartik Subtheme in Drupal 8](https://www.ostraining.com/blog/drupal/how-to-create-a-bartik-subtheme-in-drupal-8/)
* Theme inherits from a base theme (```classy```, ```bootstrap``` etc.)
* Choose and Install base theme (BASETHEME)
* In ```SUBTHEME.info.yml``` set base theme to inherit from
```
...
base theme: classy
...
```
* Leverages markup and default classes of a good base theme like classy
* Disadvantage is that a lot of markup (TWIG template files) may need to be overridden

## Design Mockup Review
* After deciding to implement Starter theme or Sub-theme for a particular design, perform a _Mockup Review_
* Mockup should provide
  * HTML/CSS/JavaScript files
  * Images
  * YouTube video links
  * Logo
  * favicon
* For each page (Home, Products, Services, Contact, Search etc.)
  * Identify page layout (note differences page to page)
  * _Identify regions needed_
  * Note user experience features and characteristics
    * Fonts
    * Menu type, Fixed header, sticky header etc
    * Search box behavior
    * Slideshow ,carousel,
    * Icons
    * Animations
    * Footer design
* Identify content types
* Identify taxonomy categories / terms
* Identify views
* Select Layout tool (_**Layout Builder**_, _**Display Suite**_, _**Paragraphs**_, _**Panels**_)

## Starter Theme Implementation



## Sub-Theme Implementation
* Choose / Install base theme
* Create theme folder (i.e themes/custom/SUBTHEME)
* Create ```SUBTHEME.info.yml``` file
  * Set ```base theme: BASETHEME```
* If required, incorporate Bootstrap (or other CSS framework) files   
* Create ```SUBTHEME.libraries.yml``` file  
  * Add Google fonts, FontAwesome, Javascript Libraries
* Add libraries file references to ```SUBTHEME.info.yml``` file 
* Copy (or create) site logo, favicon, screenshot image to folder
* Copy mockup CSS and JS to ```css/``` and ```js/``` folders
* Use _**SMACSS**_ standard to organize CSS files
  * [CSS File Organization](https://www.drupal.org/docs/develop/standards/css/css-file-organization-for-drupal-8)
  * Minimum set of files ```base.css```, ```layout.css```, ```component.css```
  * Organize CSS and JS files into subdirectories
    * ```css/base```, ```css/layout```, ```css/components``` etc.
    * ```js/components```, etc.
* Add desired regions to ```SUBTHEME.info.yml```
* Use ```libraries-override``` key in ```SUBTHEME.info.yml``` file to override CSS and JavaScript
* Example below overrides classy message.css with sassy version (not shown)
```
# sassy.info.yml
name: Sassy
type: theme
description: 'A Classy sub theme but a little more Sassy'
core: 8.x
base theme: classy
libraries-override:
  classy/messages: sassy/messages
```
```
# sassy.libraries.yml
messages:
  version: VERSION
  css:
    theme:
      css/messages.css: {}
``` 
* Install theme and set as default theme
* Perform site building
  * Configure content paths with ```pathauto```
  * Create content types
  * Create taxonomy categories / terms (if required)
  * Generate sample content
  * Create Views
* Implement Design Page-by-Page
  * Incorporate Mockup CSS / JS into page layout and components
  * Over-ride page / region / block templates as necessary

### Example Design Mockup Review and Sub-Theme Implementation (_**eg**_ theme)
* From  _**OSTraining - How to Design Drupal 8 Themes**_
```
* Design Theme for fictional Elegant Gardens website
* Page mockups and assets are located in ```Development/mockups/eg```
* This design uses a Sub-theme based on ```classy``` base theme

### Design Mockup Review
* Mockups should provide all html/css/javascript files_
* For each page (home, products, services, contact, search etc.)
  * Identify page layout (note differences page to page)
  * Identify regions needed
  * Is page responsive ?
  * Note user experience features and characteristics
    * Fonts
    * Fixed header
    * Search box behavior
    * Full page "slider"
    * Icons
    * Animations
* Identify content types
* Identify taxonomy categories / terms
* Identify views
* Select Layout tool (Layout Builder, isplay Suite, Paragraphs, Panels)
      
#### Responsive
* Site doesn't appear to take responsive design into  consideration
   
#### Navigation
* Horizontal, selected link is highlighted
* Logo is svg file
* Doesn't adjust for smaller screen sizes

#### Home Page
* Header image
* Three columns of content, middle column has a set of links
* Probably can just create a front page and use custom css to produce the columns ?
  * Also consider creating a Landing Page content type
  * Use a block for each column ?
* Note: Author used Banner content type and blocks for home / front page but  
doesn't explain this decision
           
#### Services Page
* Need to create Services content type
* Need to create page view to show services in a grid

#### Blog Page
* Create Blog content type
  * Uses sprites for author, post date, comments icon
  * Replace with font-awesome icons ?
* Two column page design, use block view for archive list
* Note: Author decided to use basic Article content type for blog instead of Blog content type
  
#### Contact Page
* Use standard Contact form
* Will need custom css styling

### Sub-Theme Implementation
* Create ```themes/custom/eg``` folder
* Create ```eg.info.yml``` file
* Create ```eg.libraries.yml``` file
  * Add google fonts
* Copy mockup ```screenshot.png, logo.svg and favicon.ico``` to theme folder
* Copy ```Development/mockups/eg/css/styles.css``` to theme ```css/base/```
* Decide on and add desired regions to ```eg.info.html```
  * Author doesn't explain why he chose these particular regions
* _At this point enough of the sub-theme iniital work is done - move to  
initial site building phase_

### Site Building
#### Create content types
* Service Content type
* Banner Content - for site front page
* Article (Blog) Content type
* _Generate various content before working on templates_
  * Articles
  * Banner
  * Services
  
#### Create Views  
* Create Services Page view
* Create Article / Blog page view
* Note: Author uses fields option to build Blog view
* Construct Home Page as a set of blocks
  * Create "Work" block view
    * This is a view for articles tagged with work
    * Note: The need for this view wasn't very obvious from the analysis of the  
    mockup
  * Create "Banner View" block view
  * Create "Who" custom block
  * Create "My Philosophy" custom block
  * Place blocks in appropriate regions
* **_Note:_** Not sure why author didn't use built-in Front page view for the front page

#### Contact form
* Create contact form
* Add contact form link to main navigation menu

### Sub-Theme Template Overrides
* Create ```web/themes/custom/eg/templates/page--front.html.twig``` from  
```web/core/themes/classy/templates/layout/page.html.twig```
* Note: At this point suthor has us copy CSS files he built  
  BUT DOESN'T EXPLAIN HOW THEY WERE BUILT!! 
* This is really a lot of the work of integrating the Mockup CSS into the theme  
  
### Misc Additions
* Replace floats with flexbox -- DONE
* Add and style Article page  -- DONE
* Review CKEditor config and style content with CKEditor 
* Implement responsive navigation bar / site header - DONE but revisit
* Make site responsive -- DONE
* Add Blog Image style and Responsive Image style -- DONE
* Use font-awesome for Article / Blog icons  -- DONE
* Style and get search box working  -- TODO
  * Re-style search box button
   * Fix search form border - doesn't look right on FF
* Add footer regions and style -- DONE
  * Use footer-mockup.png  -- TODO
  * Add social media icons -- DONE
* Fix block region demonstration page  -- DONE
* Review and set up Responsive Images  -- DONE
* Check site on all browsers and mobile devices
  * Use ngrok
* Use layout builder to style Article and Service content -- TODO
* Add and style pagers for Blog and Services page -- TODO
* Investigate Smart Trim module -- TODO
* Center content on mobile and tablet views
* Experiment with e-commerce solutions  

```
