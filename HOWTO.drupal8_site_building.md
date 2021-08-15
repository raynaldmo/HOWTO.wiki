
   * [Drupal 8 Resources](#drupal-8-resources)  
   * [Drupal 8 Improvements](#drupal-8-improvements)  
      * [Theming](#theming)  
         * [HTML5](#html5)  
         * [CSS Architecture](#css-architecture)  
         * [Twig](#twig)  
         * [Modern best practices for CSS &amp; JS](#modern-best-practices-for-css--js)  
      * [Configuration Management Initiative(CMI)](#configuration-management-initiativecmi)  
      * [Blocks](#blocks)  
         * [Custom Blocks](#custom-blocks)  
      * [Multilingual Support](#multilingual-support)  
   * [Drupal 8 E-commerce](#drupal-8-e-commerce)  
   * [Drupal 8 Site Building](#drupal-8-site-building)  
      * [Useful Modules](#useful-modules)  
      * [Planning](#planning)  
      * [Content / Content Types](#content--content-types)  
         * [Display Modes](#display-modes)  
         * [<a href="https://www.ostraining.com/blog/drupal/what-are-view-modes-in-drupal-8/" rel="nofollow">What are View Modes</a>](#what-are-view-modes)  
         * [Content Moderation](#content-moderation)  
      * [Layout Options](#layout-options)  
         * [Twig Templates](#twig-templates)  
         * [WYSIWYG / CKEditor Templates](#wysiwyg--ckeditor-templates)  
         * [UI Based Layout Options](#ui-based-layout-options)  
      * [Menus](#menus)  
      * [Forms](#forms)  
      * [Views](#views)  
         * [View Type](#view-type)  
         * [Displays](#displays)  
         * [Display Formats](#display-formats)  
         * [Sorting and Filtering](#sorting-and-filtering)  
         * [Contextual Filters](#contextual-filters)  
         * [Relationships](#relationships)  
         * [Field Rewrites](#field-rewrites)  
         * [Customizing Views](#customizing-views)  
         * [Advanced View Settings](#advanced-view-settings)  
         * [Theming Views](#theming-views)  
         * [Views Add-on modules](#views-add-on-modules)  
      * [Media Management](#media-management)  
         * [Before Drupal 8.8](#before-drupal-88)  
            * [Manage Images and Videos](#manage-images-and-videos)  
         * [After Drupal 8.8](#after-drupal-88)  
         * [Image Management](#image-management)  
      * [Email Management](#email-management)  
      * [Social Media](#social-media)  
      * [People / Users](#people--users)  
      * [Search](#search)  
      * [Core Search](#core-search)  
      * [Search API](#search-api)  
      * [Manage](#manage)  
         * [Configuration Management](#configuration-management)  
      * [Cron](#cron)  
      * [Search](#search-1)  
   * [Drupal Security](#drupal-security)  
   * [Drupal DevOps](#drupal-devops)  
      * [Local Development](#local-development)  
         * [Installation with ddev-site-install script](#installation-with-ddev-site-install-script)  
         * [Installation with RNJ Profile](#installation-with-rnj-profile)  
         * [Distribution Installation](#distribution-installation)  
      * [Drush](#drush)  
      * [Composer](#composer)  
         * [Version patterns](#version-patterns)  
         * [Caret (^) vs Tilde (~)](#caret--vs-tilde-)  
         * [Adding a New Module](#adding-a-new-module)  
         * [Updating Modules](#updating-modules)  
         * [Removing Modules](#removing-modules)  
         * [Development Dependencies](#development-dependencies)  
         * [Patching Modules](#patching-modules)  
         * [Regenerate Lock File](#regenerate-lock-file)  
         * [Updating Drupal Core](#updating-drupal-core)  
      * [Deployment](#deployment)  
         * [Initial Site Deployment](#initial-site-deployment)  
         * [Launch Live Site](#launch-live-site)  
         * [Site Updates](#site-updates)  
      * [Applying Patches](#applying-patches)  
# Drupal 8 Resources
* [Drupal Tutorials](https://www.ostraining.com/blog/drupal/)
* [The Best of 2020 Drupal News](http://www.theweeklydrop.com/archive/issue-467)
* [Drupal 8 Explained](https://bitbucket.org/raynaldmo/d8dev/downloads/Drupal-8-Explained-8.5x11-OSTraining-23-Aug-2017.pdf)  
* [Top 5 List of Top Ten Lists about Drupal Talent & Careers in the U.S.](https://www.drupaleasy.com/blogs/gwendolyn/2018/01/top-5-list-top-ten-lists-about-drupal-talent-careers-us?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)
* [WebWash](https://www.webwash.net/)  

# Drupal 8 Improvements 
* Drupal introduces some major improvements over Drupal 6/7
  * Theming
  * Configuration Management Initiative(CMI)
  * Block Types
  * Media Management
  * Multilingual Support

## Theming
* [Drupal 8 Theming Guide](https://drupalize.me/tutorial/what-theme?p=2512) 
* Increased Learnability 
  * Use ```THEMENAME.theme``` instead of ```template.php```
  * No more ```hook_process```
* New Twig theme engine doesn't require PHP knowledge
  * Twig syntax is similar to other templating languages syntax 
* Secure by default
  * D6/D7 theme layer has been major source of security vulnerabilities - easy to output un-sanitized strings
  * Twig escapes variables by default  
 Responsive & Mobile 
* Core themes are all responsive
* Mobile support is built-in
* Support for responsive images, tables and touch friendly buttons
* Fast by default
  * JavaScript and CSS aggregation is turned on by default   

### HTML5
* Markup in D8 core is all HTML5
  * HTML5 tags are used: header, nav, article etc.
  * HTML5 input types are used: phone, date, email etc.

### CSS Architecture
* Based on [SMACSS](https://smacss.com/) (Scalable and Modular Architecture for CSS) and [BEM](http://getbem.com/)  
* Theme development options (sub-theme or not)
  * Core -> Classy -> Bartik
  * Core -> Classy -> Your-custom-theme
  * Core -> Your-custom-theme

### Twig
* Basically a way to output variables inside HTML
* Replaces ```phptemplate```
* By default sanitizes all dynamic content

### Modern best practices for CSS & JS
* JavaScript defined and included as libraries
  * Defined in ```system.libraries.yml``` file
* Inclusion of 3rd party libraries: ```Modernizer```, ```underscore.js```, ```backbone.js```
* ESLint and coding standards

## Configuration Management Initiative(CMI)
* [Configuration Management in Drupal 8: The Key Concepts](https://www.lullabot.com/articles/configuration-management-in-drupal-8-the-key-concepts)  
* [Manage Your Drupal 8 Site Configurations](https://www.adcisolutions.com/knowledge/manage-your-drupal-8-site-configurations?utm_source=PANTHEON_STRIPPED&utm_medium=PANTHEON_STRIPPED&utm_campaign=PANTHEON_STRIPPED&utm_term=PANTHEON_STRIPPED&utm_content=PANTHEON_STRIPPED)  
* [Configuration Management Gotcha's](https://www.freelock.com/blog/john-locke/2016-12/drupal-8-configuration-management-real-world-workflow-and-gotchas)  
* [A Practical Guide to Configuration Management in Drupal 8](https://www.isovera.com/blog/practical-guide-configuration-management-drupal-8?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170817)  
* [Configuration Management: Tips, Tricks & Perspective [NEDCamp 2017]](https://www.isovera.com/blog/configuration-management-tips-tricks-perspective-nedcamp-2017)  
* [MANAGING COMPLEX CONFIGURATION WITH DRUPAL 8](https://chromatichq.com/blog/managing-complex-configuration-drupal-8)  
* Configuration management allows configuration to be synchronized between environments (_dev, stage, prod_)
* Use Case:
  * Modify/change a view in dev and/or staging site
  * We want to make same change in production site - doing so manually is error prone
  * In D6 and D7 there's no consistent way to sync the change
* CM UI is provided for importing, exporting, comparing and synchronizing configuration
  * Drush commands are also available for import/export/compare
* For development, CM provides
  * A consistent API to save/retrieve configuration
  * A central place for modules to store configuration data
  * Default configuration is stored in YAML files in (```{module}/config/install``` directory)
  * _**Configuration belongs to the site and not module(s)**_
* D6/D7 functions that _can_ be replaced by CM APIs
  * ```variable_set()```, ```variable_get()```, ```variable_del()```
  * ```hook_update_N()```
  * drush features-update
  * CTools Exportables (ctools_export_object(), ctools_export_load_object())
  * ```$conf[...]```
* D6/D7 modules replaced
  * Strongarm

## Blocks
* [Transitioning from Drupal 7 to Drupal 8: programatically creating blocks](http://befused.com/drupal/block-programmatically)  
* A block is essentially a stand-alone container that can be used to house _**any content**_ 
  * A search form
  * Archive list of content links
  * Media share buttons / links)
  * View of some content
* Drupal 8 introduces _**Block Types**_
  * Similar to Content types but completely separate
* Block are _Field-able_
  * Fields can be added to Blocks
  * Different fields can be added to each Block type
  * Fields can be managed
  * Display can be managed (remove label, choose image style etc.)
* Block configuration is exportable
* Advantages of new Block functionality
  * Reduces need for contrib modules
  * Don't need MultiBlock, Context, Bean modules
  * Gives more layout options
  * Configuration can be shared and/or deployed  
* Block Configuration
  * ```admin/structure/block/block-content```
  * ```admin/structure/block/block-content/types```

### Custom Blocks
* Two approaches in creating a custom block
* Custom block type (This is equivalent to adding a content type)
  * Navigate to admin/structure/block/block-content/types and click "Add custom block type"
  * Add label
  * Since blocks are entities we can add fields to them
    * Add Image field
    * Add Full Name field
    * Add description field
  * Place block in region
* Create a custom content type and use view to generate block (Preferred method ?)
  * Create "Featured Adventurer" content type
  * Create "Featured" Adventurer view with block "Display"
  * Place block in region

## Multilingual Support
* [Drupal 8 Multilingual APIs](https://lingotek.com/ebook-drupal-8-multilingual-apis) 


# Drupal 8 E-commerce
* [Ecwid Review: Ecommerce For Any Website](https://www.websitetooltester.com/en/reviews/ecwid-review/)
* [Ecwid Ecommerce Shopping Cart](https://www.drupal.org/project/ecwid_shopping_cart)
* [Ecwid for Drupal 8](https://support.ecwid.com/hc/en-us/articles/360008289160-Ecwid-for-Drupal-8)
* [Drupal E-commerce](https://www.adcisolutions.com/knowledge/how-create-ecommerce-website-drupal?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_478_03_18_2021)

# Drupal 8 Site Building 
* [Webwash - Drupal 8 Site Building Master Class](https://www.webwash.net/product/drupal-site-building-masterclass/) 
* [The Right Tool for the Job: Content Layout in Drupal 8](https://www.youtube.com/watch?v=r7BpRRgdnqo)  
* [Best Practice Site Architecture in D8](https://pantheon.io/resources/best-practice-drupal-8?utm_medium=Online%20Advertising&utm_source=Weekly%20Drop&utm_content=Drupal%208%20Webinar&utm_ad_group_name=Text&utm_campaign=2018%20Weekly%20Drop)  
* [Page Builder Tools in Drupal 8.5](https://www.ostraining.com/blog/drupal/drupal-85/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_328_03_01_2018)  
 
* Building a Drupal site involves the following activities
  * Planning
  * Content / Content Type Design
  * Layout
  * Views
  * People
  * Search
  * Security
  * Management

## Useful Modules
* [Drupal 8 Modules You Can't Live Without](https://evolvingweb.ca/blog/drupal-8-modules-you-cant-live-without) 
* [Admin Toolbar](https://www.drupal.org/project/admin_toolbar)
* [Pathauto](https://www.drupal.org/project/pathauto)
* [Redirect](https://www.drupal.org/project/redirect)
* [Paragraphs](https://www.drupal.org/project/paragraphs)
* [Honeypot](https://www.drupal.org/project/honeypot)
* [Add to Any](https://www.drupal.org/project/addtoany)
* [Metatag](https://www.drupal.org/project/metatag)
* [Menu Trail by Path](https://www.drupal.org/project/menu_trail_by_path)
* [File Entity Browser](https://www.drupal.org/project/file_browser)
* [Block Visibility Groups](https://www.drupal.org/project/block_visibility_groups)
* [Diff](https://www.drupal.org/project/diff)
* [Asset Injector](https://www.drupal.org/project/asset_injector)
* [Contact Storage](https://www.drupal.org/project/contact_storage)
* [Webform](https://www.drupal.org/project/webform)
* [Scheduled Updates](https://www.drupal.org/project/scheduled_updates)  
* [Simple Google Maps](https://www.drupal.org/project/simple_gmap)
* [Focal Point](https://www.drupal.org/project/focal_point)
* [Rules](https://www.drupal.org/project/rules)
  * [Introduction to the Rules Module](https://www.drupaleasy.com/introduction-rules-module)
  * [Learning the Rules Framework](https://drupalize.me/series/learning-rules-framework-series#:~:text=The%20Rules%20module%20allows%20site,whenever%20certain%20conditions%20are%20met.)
* [How to Add Menus using Toolbar Menu in Drupal 8](https://www.webwash.net/how-to-add-menus-using-toolbar-menu-in-drupal-8/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_338_05_10_2018)  
* [Masquerade](https://www.drupal.org/project/masquerade)
* [Entityqueue](https://www.drupal.org/project/entityqueue)
* [Social Media Links Block and Field](https://www.drupal.org/project/social_media_links)
* [Single Page Site](https://www.drupal.org/project/single_page_site)
* [Recreate Block Content](https://www.drupal.org/project/recreate_block_content)
* [Configuration Split](https://www.drupal.org/project/config_split)
  * [Set up and Use Configuration Split Module](https://drupalize.me/tutorial/set-and-use-configuration-split-module?p=2458)
* [Calendar](https://www.drupal.org/project/calendar)
  * [How to Create a Calendar in Drupal 8](https://www.ostraining.com/blog/drupal/d8-calendar/)

## Planning
_TBD_

## Content / Content Types
* [How to Embed Just About Anything in Drupal 8 WYSIWYG with Entity Embed and URL Embed](https://www.lullabot.com/articles/how-to-embed-just-about-anything-in-drupal-8-entity-embed-url-embed)  
* [How to Manage Media Assets in Drupal 8](https://www.webwash.net/manage-media-assets-drupal-8/)  
* [How to Install CKEditor Plugins in Drupal 8](https://www.ostraining.com/blog/drupal/how-to-install-ckeditor-plugins-in-drupal-8/)
* [Adding CKEditor plugins to Drupal 8](http://activelamp.com/blog/drupal/drupal8-ckeditor-plugin/)
* [Inline Entity Form](https://www.drupal.org/project/inline_entity_form)

### Display Modes
* [Display Modes: View Modes and Form Modes](https://www.drupal.org/node/2511722)

### [What are View Modes](https://www.ostraining.com/blog/drupal/what-are-view-modes-in-drupal-8/)

### Content Moderation
TBD

## Layout Options
* [How to Implement Layouts using Bootstrap Layouts in Drupal 8](https://www.webwash.net/implement-bootstrap-layouts-drupal-8/)  
* [New in core: a layout builder for Drupal 8.5.0](https://www.previousnext.com.au/blog/new-core-layout-builder-drupal-850)  
* Drupal Layout System Fundamentals
  * Consists of themes and modules
  * Theme define _regions_
  * _Blocks_ are then placed in these regions
* Blocks
  * [Block Visibility Groups](https://www.drupal.org/project/block_visibility_groups)
* [Context](https://www.drupal.org/project/context)  
  * Allows you to manage contextual conditions and reactions for different portions of your site
* [Paragraphs](https://www.drupal.org/project/paragraphs)  
  * [Flexible Page Layouts and Elements with Paragraphs](https://www.youtube.com/watch?v=7R4Hsf19wCU)  
  * [Paragraphs in Drupal 8](https://www.youtube.com/watch?v=ZkK_w4C2nU4)

### Twig Templates  
* [Twig Templates](https://github.com/raynaldmo/HOWTO/wiki/HOWTO.drupal8_theming#twig-templates)
* Using a custom Twig template for layout gives complete control of the layout - but requires  
theming expertise

### WYSIWYG / CKEditor Templates
_TBD_

### UI Based Layout Options
* Using a UI based Layout tool requires no theming expertise but provides less flexibility than using a 
custom Twig template
* [Layout Builder](https://www.drupal.org/docs/8/core/modules/layout-builder)
  * [OSTraining - Drupal 8 Layout Builder](https://www.ostraining.com/class/drupal-8-layout-builder/)
  * [Drupalize.me - Learn Drupal's Layout Builder](https://drupalize.me/series/learn-drupals-layout-builder)
  * [Bootstrap Layout Builder](https://www.drupal.org/project/bootstrap_layout_builder)
  * [Layout Builder vs. Paragraphs](https://evolvingweb.ca/blog/designing-flexible-content-model-drupal-layout-builder-paragraphs)
* [Display Suite](https://www.drupal.org/project/ds)  
  * Allows you to take full control over how your content is displayed using a drag and drop interface. Arrange your nodes, views, comments, user data etc. the way you want.
* [Panels](https://www.drupal.org/project/panels)  
  * [Building Websites in Drupal 7 Using Panels](https://drupalize.me/series/building-websites-drupal-7-using-panels) 
  * Allows creation of customized layouts. It's a drag and drop content manager that lets you visually design a layout and place content within that layout.
  * Panels is an API and requires an implementing module (_Page Manager_ or _Panelizer_)
* [Page Manager](https://www.drupal.org/project/page_manager)  
  *  Enables the creation of new pages, and allows placing blocks within that page.
  * [Panelizer](https://www.drupal.org/project/panelizer)  
  * Allows you to use panels on any _Entity_ type

## CKEditor
* [Buttons not appearing for CKEditor](https://www.drupal.org/project/drupal/issues/2649546)
  * See explanation #4

## Menus
* [How to add a Login / Logout link in Main navigation menu](https://drupal.stackexchange.com/questions/206601/how-to-add-a-login-logout-link-in-main-navigation-menu)

## Forms
* [How to Create a Contact Form with Webform in Drupal 8](https://www.ostraining.com/blog/drupal/how-to-create-a-contact-form/)
* [Getting Started with Webform in Drupal 8](https://www.webwash.net/getting-started-webform-drupal-8/)
* [Placing the Contact form in a block in Drupal 8](https://www.peacog.com/drupal-blog/placing-contact-form-block-drupal-8)
* [Contact Storage Messages View](https://www.drupal.org/node/2718407)

## Views
* [How to Use the Views Module in Drupal](https://www.ostraining.com/class/views/)
* [Custom Sorting in Drupal Tutorial](https://evolvingweb.ca/blog/custom-sorting-drupal-tutorial)
  * Uses [Entityqueue](https://www.drupal.org/project/entityqueue)
* [Custom Sort Drupal Content with the Draggable Views Module](https://www.metaltoad.com/blog/custom-sort-drupal-content-draggable-views-module)
* Views is basically a SQL query builder  
* _View Configuration Overview_
  * Select what data to output using a _View Type_
  * Configure how you will output the data using a _Display_
  * Tell Views how to format the data using a _Display Format_

### View Type   
* View Type selects what Views is building a list of
  * Content (most views display content)
  * Content Revisions
  * Comments
  * Log Entries (new in D8)
  * Files
  * Taxonomy Terms
  * Users
  * Custom Blocks
  * Custom Block Revisions
* Modules can implement additional view types
* **TIP:** If your view will use _Relationships_, use _View Type_ that has references to other 
entities, rather than the View Type that has references to it. This will generate more efficient SQL queries.

### Displays
* Displays is how _**Views**_ presents or "packages" your data  
* Master
  * Useful when you have two or more displays and want to make a change to all of them.
  * This display may be hidden (Can always be set to show via settings (```/admin/structure/views/settings```)
* Page
* Block
* Attachment
  * A view display that is attached to another view display
  * Examples:
    * d8md8v.dev - Available Property Listing (see Selectable Pages and Attachment _Displays_) 
    * **TIP:** 
      * Check that filters on the _Attachment_ display and display(s) it's attached to are the same
* Embed (new in D8)
  * Used to embed Views output in pages using views_embed_view() function
* Entity Reference (new in D8)
* Feed
* RSS Feed
* REST Export (new in D8)
* **TIP:** It's better to have separate views with one or two _Displays_ than have a 
single view with lots of _Displays_.

### Display Formats
* Tell Views how to _format_ data
* D8 has four built-in Display Formats - modules can add more
* Unformatted List
  * Use if output is to be mainly styled using custom CSS
* HTML List
  * Similar to Unformatted List but output is wrapped in list (ul/ol) tags
* Grid
  * Similar to table but uses CSS (not table tag) to form rows and columns - easier to make responsive
* Table
  * [How to Add Responsive Tables to Content in Drupal 8](https://drupalize.me/blog/201409/how-add-responsive-tables-content-drupal-8)
  * Generates HTML table - can be more difficult to make responsive 
* Display Contents - tells Views what to display
  * Fields 
    * Gives complete control on what will be displayed
  * Content/Entity
    * Uses Drupal's built-in rendering of the entity and content/entity _Display Mode_
  * Search 

### Sorting and Filtering
* Sorting lets you specify the order you want your results to be displayed
* Configure via _SORT CRITERIA_ in Views UI
* Multilevel sort (sort within sorts)
  * For table _Display Format_ use _Grouping_ to group output by a particular sort criteria
* Exposed sort fields
  * Displays sort criteria in a select list for users
* Filters are a way of selecting information when Views creates a query
* Filters map to SQL query 'WHERE' clause
* Configure via FILTER CRITERIA in Views UI
* Compound (AND/OR logic) filters can be configured
* For exposed filters use [Better Exposed Filters](https://www.drupal.org/project/better_exposed_filters) for more flexible UI

### Contextual Filters
* Filters require the site builder to select the value(s) to filter on and/or expose filter(s) to users  
* This can lead to single view with many displays - each with different filter criteria  
* Using _Contextual filtering_ is a better way.
* Contextual filters are like exposed filters but take the filter value from the URL
* **TIP:** If filter is an entity reference (e.g taxonomy term) then URL value is the entity id 
* In addition to using a value in URL, contextual filters can create a default value  
from environment in which view is being displayed in.
  * Node/Entity ID if it's a page
  * User ID if it's a logged-in user
  * and more
  * This ability makes contextual filters very useful for blocks.
* Contextual Filter Options
  * What the filter should do if there isn't a value in the URL
  * What the filter should do if value is in URL (includes any default value)
  * Other options that are independent of how the value gets set

### Relationships
* **_Relationships implement SQL JOINs for Views_**
* Relationships come into play when content has _Entity_ references (user, media, taxonomy term etc.)  
* Without a relationship, only the ID of the entity that is referenced can be displayed
* When a _Relationship_ is added, all fields of the related entity become available in the View for:
  * Displaying as fields
  * Sorting 
  * Filtering
* **TIP**: If a view is going to use an entity reference (e.g taxonomy term etc.) in contextual filter
  * Add entity reference via _Relationship_ first - this will make more fields available for  
    contextual filter
  * Then add/configure contextual filter

### Field Rewrites
* In a view, click on a field to bring up modal, open "REWRITE RESULTS" and "REPLACEMENT PATTERNS" drop-downs
* Options
  * Override the output of this field with custom text
    * **TIP:** If you want to use an arbitrary field in a "REPLACEMENT PATTERNS" for the field that's being rewritten, ensure that field appears _before_ the field being rewritten in the FIELDS section of the view
  * Output this field as a custom link - the field to link to any URL (internal or external)
* If-then-else conditional rewrites
  * Use when you'd like to display one of two different fields depending on some condition

### Customizing Views
* These settings are in the middle column settings in _Views_
  * Display(Page, Block, Attachment, Embed) settings
  * Header
  * Footer
  * No Results Behavior
  * Pager

### Advanced View Settings
* Exposed Form
  * Exposed form in block - puts exposed filters in a block instead of being part of the view
    * **TIP:** If enabled, may need to enable "Use AJAX" 
  * Exposed form style - Can use Better Exposed Filters contrib to get more options
* Other
  * Machine name
    * Internal name _Views_ gives to a _Display_ (page_1 etc.)
  * Administrative comment
  * Use AJAX
    * If enabled, _paging, table sorting, and exposed filters_ will use AJAX for updating instead of full page refresh
  * Hide attachments in summary
  * Contextual links
  * Use aggregation
  * Query settings
  * Caching
  * CSS class
    * Sets CSS class(es) on the outermost div of a View

### Theming Views

### Views Add-on modules
* [Views Slideshow](https://www.drupal.org/project/views_slideshow)  
* [Views Infinite Scroll](https://www.drupal.org/project/views_infinite_scroll)  
* [Views Accordion](https://www.drupal.org/project/views_accordion)  
* [Views Field View](https://www.drupal.org/project/views_field_view)  
* [Simple Timeline](https://www.drupal.org/project/simple_timeline)  

## Media Management
* [Drupal Media Initiative](https://www.drupal.org/about/strategic-initiatives/media) 
* Traditionally Drupal has been weak when it comes to Media Management and has left it  
to contrib modules to handle media assets. 
* Most used D7 contrib modules are 
  * [D7 Media](https://www.drupal.org/project/media)  
  * [Scald: Media Management made easy](https://www.drupal.org/project/scald)  
  * Configuring either of the above modules isn't straightforward
* D8 now ships with built-in Media Management
* Media module maintainers have worked together to bring a unified Media Management solution for D8
* At a minimum, a Media Management system should:
  * Provide ability to store media / assets
  * Allow users to easily browse stored media
  * Allow users to easily embed media into any content

### Before Drupal 8.8
* [How to Use the New Media Features in Drupal 8.4](https://www.ostraining.com/blog/drupal/media-drupal-8/)  
* [Reusable Images and Files with Media Bundles in Drupal 8](https://www.ostraining.com/blog/drupal/media-bundles/)   
* [How to Manage Media Assets in Drupal 8](https://www.webwash.net/manage-media-assets-drupal-8/)  
* [Managing Media Assets using Core Media in Drupal 8](https://www.webwash.net/managing-media-assets-using-core-media-in-drupal-8/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_339_05_17_2018)
* [How to Embed Just About Anything in Drupal 8 WYSIWYG with Entity Embed and URL Embed](https://www.lullabot.com/articles/how-to-embed-just-about-anything-in-drupal-8-entity-embed-url-embed)  
* [Select Embeddable Media Assets in Drupal 8 with Entity Browser](https://www.ostraining.com/blog/drupal/select-embeddable-media/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_321_01_11_2018)  
* D8 Media Management components
  * [Media entity](https://www.drupal.org/project/media_entity) 
    * Provides ability to store media / assets 
    * _Media entity_ is basically a content type customized for media (files, images, videos, tweets, etc.)
    * Provides a 'base' entity for all media (local files, YouTube videos, Tweets, images etc.)
    * Provides basic functionality to store media/assets
    * Works with [Media provider modules](https://drupal-media.gitbooks.io/drupal8-guide/content/modules/media_entity/type_providers.html) modules that extend the functionality of _Media Entity_
  * Media provider modules  
    * [Media Entity Image](https://www.drupal.org/project/media_entity_image) -  Handles Images
    * Audio
    * Slideshow
    * [Video Embed Field](https://www.drupal.org/project/video_embed_field) - Handles embedded Videos (YouTube, Vimeo etc.)
    * Twitter
    * Instagram
    * Document - Handles PDF files
    * Slideshare
    * Video (local)
    * Tumblr
    * Facebook
    * Audio embed field (sandbox)
  * [Entity Browser](https://www.drupal.org/project/entity_browser)  
    * Allows users to easily browse stored media / assets
    * When embedding an entity (content) via WYSIWYG, brings up a modal or iFrame to browse and select entities
    *  See [Browse Assets using Entity Browser](http://courses.webwash.net/courses/157205/lectures/2806422)  
  * [Entity Embed](https://www.drupal.org/project/entity_embed)
    * Allows users to easily embed media into any content
    * D8 core comes with basic support for only embedding images via WYSIWYG editor
    * Entity Embed and URL Embed allow _any_ entity (nodes, taxonomy terms, comments, users, profiles, forms, media entities, Tweets, Facebook posts) to be embedded within WYSIWYG editor text area
    * Entity Embed + URL Embed provide a standardized solution for embedding any entity or remote URL content
    * Creates Embed button in WYSIWYG editor toolbar
 
#### Manage Images and Videos
* Download and enable the following contrib modules
* Media Entity
  * Creates Media bundles page (/admin/structure/media)  
* Media Entity Image  
* Video Embed Field  
* [Entity API](https://www.drupal.org/project/entity)  
* [Embed](https://www.drupal.org/project/embed)  
* [Entity Embed](https://www.drupal.org/project/entity_embed)  
* [Entity Browser](https://www.drupal.org/project/entity_browser)  
* [Media Entity Browser](https://www.drupal.org/project/media_entity_browser)  
* [Inline Entity Form](https://www.drupal.org/project/inline_entity_form)
* [Ctools](https://www.drupal.org/project/ctools)  

### After Drupal 8.8
* [D8 Media Core module](https://www.drupal.org/docs/8/core/modules/media)  
* [Learn Drupal 8 Media Module](https://www.ostraining.com/class/learn-drupal-8-media-module/)
* [ Managing Media Assets using Core Media in Drupal 8](https://www.webwash.net/managing-media-assets-using-core-media-in-drupal/)
* Media Management support is now fully in core !
* Install Media and Media Library modules - _**both modules are in core**_
  * Media module replaces Media Entity module
  * Media Library module replaces Entity Browser module
  * Media and Media Library modules together replace the Entity Embed module
* Go to  ```/admin/content/media``` to add media (images, videos, PDF files, etc.)
* Go to  ```/admin/structure/media``` to add new media type

### Image Management
* [Image Dimensions in Common Usage](http://paulbourke.net/dataformats/dimensions/)
* [Optimizing Images with Drupal 8 Core Features](https://www.agiledrop.com/blog/optimizing-images-drupal-8-core-features)
* [Image Cropping in Drupal with the Focal Point Module](https://www.youtube.com/watch?v=VomfkogYOjc)
* [Using the Focal Point Module for Images in Drupal 8](https://www.ostraining.com/blog/drupal/focal-point/?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171109)  
* [Better image optimization in Drupal](https://www.previousnext.com.au/blog/better-image-optimisation-drupal?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20180201) 

#### Image Styles
* [Image Styles](https://www.drupal.org/docs/user_guide/en/structure-image-styles.html) 
* [How To Manage Image Styles for Media in Drupal 8](https://www.ostraining.com/blog/drupal/drupal-8-media-image-styles/)
* Image styles allow you to upload a single image but display it in several ways
* Each display variation, or _Image Style_, is the result of applying one or more effects to the original image

#### Responsive Image Styles
* [Responsive Images](https://github.com/raynaldmo/HOWTO/wiki/HOWTO.front_end_development#responsive-images)
* [Responsive Image Styles](https://www.drupal.org/docs/user_guide/en/structure-image-responsive.html)
* [Responsive Images for Media Entities in Drupal 8](https://www.previousnext.com.au/blog/responsive-images-media-entities-drupal-8)
* [How to Set Up Responsive Images in Drupal 8](https://www.prometsource.com/blog/how-set-responsive-images-drupal-8)  
* [Setup Responsive Images in Drupal 8 - A Step-by-Step Guide](https://www.specbee.com/blogs/setup-responsive-images-drupal-8-step-step-guide)
* [Video - Responsive Images in Drupal 8](https://www.youtube.com/watch?v=OnFqYg2D1is)
* The Responsive Image module (included in Drupal core) provides responsive image styles  
  * Allows you to configure images hat are specifically sized for different screen sizes
  * Useful (for example) to make site load faster on mobile devices because image sizes are optimized for smaller screen
 
## Email Management
* [Adding a MailChimp Newsletter to Your Drupal Site](https://www.ostraining.com/blog/drupal/adding-mailchimp-newsletter/?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171104)  

## Social Media
* [Social Media Links Block and Field](https://www.drupal.org/project/social_media_links)
  * [Social Media Links Field: views plugin missing](https://www.drupal.org/project/social_media_links/issues/2975770#comment-12652102)
* [AddToAny Share Buttons](https://www.drupal.org/project/addtoany)
* [How to add Social Media Icons to a Drupal 8 Website](https://opensenselabs.com/blog/tech/add-social-media-icon-drupal-8)

## People / Users
_TBD_

## Search
## Core Search
* [ Search Pages in Drupal](https://www.webwash.net/drupal/search-pages-drupal/)
* [How to Create a Search Page in Drupal 8](https://www.webwash.net/how-to-create-a-search-page-in-drupal-8/)
* Search page configuration is located at ```admin/config/search/pages```
* Drupal creates two search pages by default ```search/node``` and ```search/user```
## Search API
* [Search, Search API and Theming Search Results](https://subscription.packtpub.com/book/web_development/9781782168737/11)

## Manage

### Configuration Management

```bash
# drupal console configuration related commands
# show current configuration
drupal debug:config

# show specific configuration settings
drupal debug:config config_form_example.settings
```

```bash
# drush configuration related command
# list configuration names
drush config-list
drush cli 

# list system related configuration
drush cli system

# list views related configuration
drush cli views

# display configuration value(s)
drush cget views.settings
drush cget system.site
drush cget system.site name

# configuration management
# on local/dev/staging site
# make/test change(s)
...
# export changes
drush cex

# commit config files and push to repo
git commit
git push

# on prod site
# pull in config files from repo
git pull

# preview and apply changes
drush cim --preview=diff
```
## Cron
* [Setting up cron (D7)](https://www.drupal.org/docs/7/setting-up-cron)  
* [Cron automated tasks](https://www.drupal.org/docs/8/cron-automated-tasks)
* Cron is a daemon that executes commands at specified intervals. These commands are called "cron jobs"
* D7 and D8 implement _"Poor man's cron"_ where cron jobs are triggered when users visit your site
  * Usually it's better to run the cron daemon on web server
* Out of the box Drupal Cron doesn't support running individual cron jobs use [Ultimate Cron](https://www.drupal.org/project/ultimate_cron) for this functionality

## Search
[Building amazing searches with Search API](https://youtu.be/ZVuR9QTBAGY)  
[Drupal 8 Module of the Week: Search API](https://dev.acquia.com/blog/drupal-8-module-of-the-week/drupal-8-module-of-the-week-search-api/29/03/2016/10201)  
[How to Implement Faceted search with Solr in Drupal 8](http://valuebound.com/resources/blog/how-to-implement-faceted-search-solr-drupal-8?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  
[Search Pages in Drupal](https://www.webwash.net/drupal/search-pages-drupal/)  
[Search (drupalize.me)](https://drupalize.me/topic/search)  

# Drupal Security
* [Useful Tips for Securing your Drupal Site](https://www.ostraining.com/blog/drupal/useful-tips-for-securing-your-drupal-site/)
* [How to Keep Drupal 8 Sites Safe](https://www.ostraining.com/class/drupal-8-security/)
* [15 Drupal Security Best Practices – Step-By-Step Guide 2021](https://www.getastra.com/blog/drupal-security/drupal-security-guide/)
* [Securing your site](https://www.drupal.org/security/secure-configuration)
* [Securing file permissions and ownership - D8/D9 version](https://www.drupal.org/docs/security-in-drupal/securing-file-permissions-and-ownership)
* [ Securing file permissions and ownership - D6/D7 version](https://www.drupal.org/node/244924)
* [A Security Checklist for Drupal 8 Sites with Private Data](https://www.lullabot.com/articles/security-checklist-drupal-8-sites-private-data)
* [How to Create a Private, Online Drupal Environment](https://www.ostraining.com/blog/drupal/drupal-8-private-online-development/) 
* [Guardr for Drupal 8: Meeting Enterprise Security Requirements](https://www.mediacurrent.com/blog/guardr-drupal-8-meeting-enterprise-security-requirements?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170518) 
* To prevent _HTTP Host header spoofing_ see
  * [Trusted Host settings](https://www.drupal.org/node/1992030)
  * [Where Is the base_url Option in Drupal 8?](https://x-team.com/blog/base_url-drupal-8/)

# Drupal DevOps
## Local Development
* [Installing Drupal](https://www.drupal.org/docs/installing-drupal)
* [Drupal core release cycle: major, minor, and patch releases](https://www.drupal.org/about/core/policies/core-release-cycles/schedule)
* [A Guided Tour of Drupal's Settings.php](https://www.ostraining.com/blog/drupal/settings-php/)
* Use composer to download code
* [Using Composer to Install Drupal and Manage Dependencies](https://www.drupal.org/docs/develop/using-composer/using-composer-to-install-drupal-and-manage-dependencies)
* _**Note:**_ As of the release of Drupal 8.8.0 - the recommend composer template changed from  
```drupal-composer/drupal-project``` to the officially supported ```drupal/recommended-project```
```
composer create-project drupal/recommended-project:VERSION <directory>
composer create-project drupal/recommended-project:9.1.8 .
```
* _**Note:**_ If using MAMP-Pro for local development be sure to set ```"Run server as: User <user_name>```
otherwise file permissions errors will occur during installation
* Install site by pointing browser to ```<site_name>.local/install.php``` ex: ```d8sites.local/install.php```
* After installation is complete, ```<site_directory>/web/sites/default/settings.php``` file
should have been created
* If for some reason ```settings.php``` file is NOT created
  *  Manually create ```settings.php``` file
  ```
  cp <site_dir>/web/sites/default/default.settings.php <site_dir>/web/sites/default/settings.php
  ```
  * Add database credentials using ```$database[]``` array
  * Generate ```$settings['hash_salt']```
  ```
  # One way to generate hash-salt
  drush php-eval 'echo \Drupal\Component\Utility\Crypt::randomBytesBase64(55) . "\n";'
  ```
* Install Drupal Console
```
composer require drupal/console:~1.0 --prefer-dist --optimize-autoloader
```
### Installation with ```ddev-site-install``` script
* Creates a vanilla Drupal 8 / 9 sites with a handful of useful contrib modules
* Run ddev-site-install script
* After site is successfully built
  * Create PhpStorm project for site
  * Update ```settings.ddev.php``` file
    * Remove comment at top of ```settings.ddev.php``` file - this will prevent ddev from modifying this file
    * Set  ```$settings['config_sync_directory'] = 'sites/default/config/sync'```
    * Add ```$config['config_split.config_split.development']['status'] = TRUE;```
* Update ```settings.prod.php``` ```$settings['hash_salt']``` with value in ```settings.ddev.php```
* Check that ```settings.php``` and ```settings.local.php``` look ok
* Execute ```ddev drush st and  ddev drush cr```
* Login to site and check all applicable modules are enabled and configured
* Export initial database
```
ddev export-db --file=Development/db/db-03-29-21.sql.gz
```
* Export initial configuration
```
# Configuration will be exported to web/sites/default/config/sync/
ddev drush cex
```
* Perform initial commit
```
git init
git add .
git ci -m "Initial commit"
```
  
### Installation with RNJ Profile
* [DRUPAL 8 INSTALLATION PROFILES](https://www.adcisolutions.com/knowledge/drupal-8-installation-profiles)  
* [How to Write a Drupal 8 Installation Profile](https://www.drupal.org/docs/8/creating-distributions/how-to-write-a-drupal-8-installation-profile#info)  
* [Install Profile Generator](https://www.drupal.org/project/install_profile_generator)
* _**TBD**_

### Distribution Installation
* [Drupal 8: Should I choose a distribution or just stick with vanilla?](https://medium.com/@sjencina/drupal-8-should-i-choose-a-distribution-or-just-stick-with-vanilla-8d37544e48a7)
* [Introducing the Rain Install Profile for Drupa](https://www.mediacurrent.com/blog/introducing-rain-install-profile-drupal)

## Drush
* Drupal 9 requires Drush version 10+
* Install Drush using composer ```composer require drush/drush```
* _**ddev**_ uses drush version installed by composer ```(vendor/drush/drush/drush)```

## Composer
* [Drupal Composer](http://drupal-composer.org/)  
* [Using Composer](https://www.drupal.org/docs/develop/using-composer)  
* [Tips for Managing Drupal 8 projects with Composer](https://www.jeffgeerling.com/blog/2017/tips-managing-drupal-8-projects-composer)  
* [Composer and Drupal are still strange bedfellows](https://www.jeffgeerling.com/blog/2017/composer-and-drupal-are-still-strange-bedfellows)  
* [Drupal 8 Composer Best Practices](https://www.lullabot.com/articles/drupal-8-composer-best-practices?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  
* [Deploying a Composer-managed Drupal application to a hosting environment.](https://drupalize.me/tutorial/deploy-hosting-environment?p=3233)
* [Commit your Composer-managed files to version control ](http://www.noreiko.com/blog/commit-your-composer-managed-files-version-control)
### Version patterns
* Latest stable version that is greater than or equal to 1.0
  * Use ^1.0
* Always dev version (ignore stable versions)
  * Use 1.x-dev
* Exact version
  * Use 1.14 etc.

### Caret (^) vs Tilde (~)
* Tilde only allows the last specified number to change
* Caret follows semantic versioning, so everything after the
"major" version number can change
* Example 1
  * ~1.0 could go up to 1.99
  * ^1.0 could go up to 1.99
* Example 2
  * ~1.0.0 could go up to 1.0.99
  * ^1.0.0 could go up to 1.99.99 <==== Semantic versioning
* Example 3
  * ~8.3 won't go to 8.4.0
  * ^8.3 will go to 8.4.x, 8.5.x, etc. to 8.9xxx
* Both operators tell Composer 'use at least this version or higher', but the ~ says "stay within the same minor release (8.3.x)", while the ^ says "stay within the same major release (all releases up to, but not including, 9.0.0)".
* _**For Drupal modules use Caret when specifying versions**_

### Adding a New Module
```bash 
# Download and add version 1.0 or whatever is the latest release in 
# the 8.x-1.x release series 
# (including alpha/beta releases, if there hasn't been a stable release yet)
composer require drupal/modulename:^1.0

# Download and add specific version
composer require drupal/modulename:1.0

# Download and add at specific Git commit
composer require "drupal/modulename:dev-1.x#dfa710e"

# Download and install dev version
composer require "drupal/modulename:1.x-dev"

# Download and install latest in 1.0 series but not
# version 1.17
composer require "drupal/modulename:^1.0 != 1.17"

```
### Updating Modules
* See what modules need updating
```
composer outdated "drupal/*"
```
* Update those specific modules
```
composer update drupal/<module> --with-dependencies --dry-run
composer update drupal/<module> --with-dependencies
...
drush updb --entity-updates  # Drupal version < 8.7
drush updb --entity-updates  # Drupal version >= 8.7
drush cex
drush cr
```
### Removing Modules
```
# Un-install module first
drush pmu -y modulename

# Remove module and module dependencies from composer.json composer.lock and filesystem
composer remove drupal/modulename
```

### Development Dependencies
```bash
# Use --dev flag. Module will be put in require-dev section
composer require --dev drupal/modulename

# When deploying code to production use --no-dev flag
composer install --no-dev
```

### Patching Modules
* [ cweagans / composer-patches ](https://github.com/cweagans/composer-patches)
* [Composer-Patches: The Dependency You Never Knew You Needed ](https://www.mediacurrent.com/blog/composer-patches-dependency-your-project-needs/)
* Steps
  * Check that ```cweagans/composer-patches``` is installed
  * Add patch to ```composer.json extra/patches``` section
  * Run 
    * ```composer validate``` - check that ```composer.json``` file is ok (no syntax errors)
    * ```composer update nothing``` - preserves current module/package version
    * ```composer update drupal/[module/package]``` - may not preserve module/package version
* Sample patch
```
    "extra": {
        "drupal-scaffold": {
            "locations": {
                "web-root": "web/"
            }
        },
     ...
        "patches" : {
            "drupal/webform" : {
                "#3196635: WebformSubmissionDevelGenerate::validateDrushParams($args) must be compatible with Drupal\\devel_generate  (https://www.drupal.org/project/webform/issues/3196635)":"https://www.drupal.org/files/issues/2021-02-04/3196635-2.patch"
            }
        },
        "composer-exit-on-patch-failure": true
    },
    "require-dev": {
        "drupal/devel": "^4.1"
    }
    ...       
```
### Regenerate Lock File
```
# Validate ```composer.json``` file
composer validate

# After updating a module with composer update drupal/modulename --with-dependencies
composer update nothing OR
composer update --lock
```
### Updating Drupal Core
* [Drupal Core Release Schedule](https://www.drupal.org/about/core/policies/core-release-cycles/schedule)
* [Releases for Drupal Core](https://www.drupal.org/project/drupal/releases)
* [Updating Drupal core via Composer](https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer)
* Drupal minor releases (9.2.x -> 9.3.0) occur every six months
* Drupal patch releases (9.2.x -> 9.2.y) occur every month
* Check to see latest release
  * ```composer outdated "drupal/*"```
* Update to _**latest stable release**_
```
composer update drupal/core "drupal/core-*" --with-all-dependencies --dry-run
composer update drupal/core "drupal/core-*" --with-all-dependencies
drush updb --entity-updates
drush cex
drush cr
```
* Update to _**a specific release**_
```
# Standard release
composer require 'drupal/core-recommended:8.9.16' --update-with-all-dependencies --dry-run
composer require 'drupal/core-recommended:8.9.16' --update-with-all-dependencies

# dev release
composer require drupal/core-recommended:8.9.x-dev --update-with-all-dependencies --dry-run
composer require drupal/core-recommended:8.9.x-dev --update-with-all-dependencies

drush updb --entity-updates
drush cex
drush cr
```
## Deployment
* Use Cloudways Cloud Hosting
* [Cloudways Review  – How it Differs from Traditional Web Hosting](https://www.coralnodes.com/cloudways-hosting-review/)
* [How to Install Drupal on DigitalOcean ](https://www.cloudways.com/blog/install-drupal-on-digitalocean/)
* [Guide to Connecting to Your Application Using SSH/SFTP](https://support.cloudways.com/how-to-connect-to-your-application-using-sftp-ssh/)
* [ Set Up SSH Keys](https://support.cloudways.com/how-to-access-your-server-using-ssh-keys/)

### Initial Site Deployment
* **ON LOCAL MACHINE**
* Create local site (with the same DRUPAL_VERSION) using ```ddev-site-install.sh``` script
* Launch local site
* Launch PhpStorm and create project for site
* Check that ```.gitignore``` is correct
* In ```settings.ddev.php``` 
  * Delete ```@file``` annotation
  * Change configuration directory to ```sites/default/config/sync```
* Create ```settings.prod.php``` file
* _**IMPORTANT:**_ Configure Config Split module _before_ initial config export
* Check and export initial configuration
  * ```ddev drush cex```
  * ```ddev drush cst```
* Export initial db snapshot
  * ```ddev export-db --file=Development/db/05-18-2021.sql.gz```
* Commit initial file snapshot to git
  * ```git init```
  * ```git config user.email <username>@company.com```
  * ```git add .```
  * ```git ci -m "Initial commit"```
* Login to Bitbucket (BB)
  * Create Bitbucket repo
  * Use _git over SSH_
  * Add public key for Git SSH access from local machine
    * [Set up an SSH key](https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/)
    * **NOTE:** public key may have already been added
    * Go to Personal settings and add public SSH key (```id_rsa.pub```)
* Push initial commit to BB repo
  * ```git remote add origin git@bitbucket.org:<user-name>/<site-name>.git```
  * ```git remote -v```
  * ```git push -u origin master```
* **On CLOUDWAYS SERVER**
* Create new site
  * Add Applications -> PHP -> Custom App
  * Go to Application Management -> Deployment Via Git
    * Generate SSH public key and add to BB repo
    * This public key is for Git access from Cloudways server
    * Click START DEPLOYMENT to pull in code from BB repo
* SSH into Cloudways server
  * Go to site directory
  * Copy ```settings.prod.php``` to ```settings.php```
  * Fill in database credentials in ```settings.php```
* Import initial database snapshot
  * Go to Application Management -> Access Details
  * Click LAUNCH DATABASE MANAGER
  * Click Import
  * Browse for ```mm-dd-yyyy.sql.gz``` file (will be under Local machine site ```Development/db``` directory)
  * Click Execute
* Check site status with drush
  * ```alias drush='vendor/drush/drush/drush'```
  * ```drush cr```
  * ```drush st``` 
  * ```drush cst```
  * ```drush updbst```
* Launch production site
  * Go to Application Management -> Access Details -> Application URL
  * Launch site via given URL: ```http://phpstack-xxxxxx-yyyyyyy.cloudwaysapps.com/web```
* Sync files from local to production
  * [How To Use Rsync to Sync Local and Remote Directories](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories)
  * From local site run cw-rsync-files.sh from Drupal root directory
```
$ cd <drupal_root_dir>
$ ls
Development	README.md	composer.json	composer.lock	vendor		web
$ cw-rsync-files <remote_host_user_name> <remote_host_ip> <site_name>
```

### Launch Live Site
* [How Do I Take My Website Live from Cloudways?](https://support.cloudways.com/how-do-i-take-my-website-live-from-cloudways/)
* Steps to Complete:
  * Register Domain name, Map Domain & Manage DNS Records
    * Use [namecheap](https://namecheap.com) to register domain name
    * Use [whatmydns.net](https://www.whatsmydns.net/) to check domain name propagation to DNS
  * Secure Site Using HTTPS
  * Configure Email
  * Set up and configure CDN
  
* Security check
* Malware scanner
* SEO 
* Backup
* Spam Control
* CDN

### Site Updates
#### Core, Themes and Modules
* [Updating Drupal core via Composer](https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer)
* Be careful exporting custom blocks !
  * See thread [How to fix a broken or missing block?](https://drupal.stackexchange.com/questions/254852/how-to-fix-a-broken-or-missing-block/254853)
  * Use [Recreate Block Content](https://www.drupal.org/project/recreate_block_content) module to recover custom blocks

#### Database and Configuration
```
drush updatedb -y; drush config-import -y;
```

#### Content
TBD

* Every Drupal 8 deployment must run through the following command chain without errors
```
drush updatedb -y; drush config-import -y; drush entity-updates -y; drush cache-rebuild
```
# apply database updates (same as running update.php)
drush updb

# same as above but do enity schema updates
# drush updb --entity-updates
```

