   * [Drupal 8 Resources](#drupal-8-resources)  
   * [Drupal Migration](#drupal-migration)  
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
      * [Display and View Modes](#display-and-view-modes)  
      * [Content Moderation](#content-moderation)  
   * [Layout Options](#layout-options)  
      * [Twig Templates](#twig-templates)  
      * [WYSIWYG / CKEditor Templates](#wysiwyg--ckeditor-templates)  
      * [UI Based Layout Options](#ui-based-layout-options)  
      * [CKEditor](#ckeditor)  
   * [Menus](#menus)  
   * [Forms](#forms)  
   * [Views](#views)  
      * [View Type](#view-type)  
      * [Displays](#displays)  
      * [Display Formats](#display-formats)  
      * [Sorting](#sorting)  
      * [Filtering](#filtering)  
      * [Contextual Filters](#contextual-filters)  
      * [Relationships](#relationships)  
      * [Field Rewrites](#field-rewrites)  
      * [Customizing Views](#customizing-views)  
      * [Advanced View Settings](#advanced-view-settings)  
      * [Theming Views](#theming-views)  
      * [Views Add-on modules](#views-add-on-modules)  
   * [Tokens](#tokens)  
   * [File Management](#file-management)  
   * [Media Management](#media-management)  
      * [Before Drupal 8.8](#before-drupal-88)  
         * [Manage Images and Videos](#manage-images-and-videos)  
      * [After Drupal 8.8](#after-drupal-88)  
   * [Image Management](#image-management)  
      * [Background Images](#background-images)  
      * [Image Styles](#image-styles)  
      * [Responsive Image Styles](#responsive-image-styles)  
      * [Image Sliders](#image-sliders)  
      * [Colorbox](#colorbox)  
   * [Email Management](#email-management)  
   * [Social Media](#social-media)  
   * [People / Users](#people--users)  
   * [Search](#search)  
      * [Core Search](#core-search)  
      * [Search API](#search-api)  
   * [Configuration Management](#configuration-management)  
   * [Cron](#cron)  
   * [Security](#security)  
      * [Private File System](#private-file-system)  
   * [GDPR &amp; Cookie Banner](#gdpr--cookie-banner)  
   * [Drupal Multisite](#drupal-multisite)  
   * [Drupal Remote Dashboard](#drupal-remote-dashboard)  
   * [Drupal Development and Tools](#drupal-development-and-tools)  
   * [Drupal Composer](#drupal-composer)  
      * [Version patterns](#version-patterns)  
      * [Caret (^) vs Tilde (~)](#caret--vs-tilde-)  
      * [Adding a New Module](#adding-a-new-module)  
      * [Updating Modules](#updating-modules)  
      * [Removing Modules](#removing-modules)  
      * [Development Dependencies](#development-dependencies)  
      * [Patching Modules](#patching-modules)  
      * [Regenerate Lock File](#regenerate-lock-file)  
      * [Updating Drupal Core](#updating-drupal-core)  
   * [Site Update Workflow](#site-update-workflow)  
      * [On Local Site](#on-local-site)  
      * [On Production (or Staging) Site](#on-production-or-staging-site)  
      * [Content](#content)  
   * [Drupal Console](#drupal-console)  
   * [Drush](#drush)  
      * [Drush Scripts](#drush-scripts)  
      * [Export Site Database](#export-site-database)  
      * [Import Site Database](#import-site-database)  
      * [Export / Import Archive](#export--import-archive)  
      * [Restore archive](#restore-archive)  

# Drupal User Guide
* [Drupalize.me | Drupal User Guide](https://drupalize.me/guide/drupal-user-guide)
# Drupal 11
* [Exploring the Drupal 11 Release: New Features and Major Enhancements](https://imagexmedia.com/blog/drupal-11-released-whats-new)
# Drupal 8+ Resources
* [OSTraining | Drupal Tutorials](https://www.ostraining.com/blog/drupal/) 
* [Drupal Book](https://selwynpolit.github.io/d9book/)
* [Top 5 List of Top Ten Lists about Drupal Talent & Careers in the U.S.](https://www.drupaleasy.com/blogs/gwendolyn/2018/01/top-5-list-top-ten-lists-about-drupal-talent-careers-us?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)
* [WebWash](https://www.webwash.net/)
* [Robert Roust Blog](https://robertroose.com/) 
* [Video | Build a Module](https://www.youtube.com/@buildamodule/featured)

# Drupal Migration
* [31 days of Drupal migrations](https://understanddrupal.com/courses/31-days-of-migrations/)
* [https://github.com/dinarcon/ud_migrations](https://github.com/dinarcon/ud_migrations)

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

## HTML5
* Markup in D8 core is all HTML5
  * HTML5 tags are used: header, nav, article etc.
  * HTML5 input types are used: phone, date, email etc.

## CSS Architecture
* Based on [SMACSS](https://smacss.com/) (Scalable and Modular Architecture for CSS) and [BEM](http://getbem.com/)  
* Theme development options (sub-theme or not)
  * Core -> Classy -> Bartik
  * Core -> Classy -> Your-custom-theme
  * Core -> Your-custom-theme

## Twig
* Basically a way to output variables inside HTML
* Replaces ```phptemplate```
* By default sanitizes all dynamic content

## Modern best practices for CSS & JS
* JavaScript defined and included as libraries
  * Defined in ```system.libraries.yml``` file
* Inclusion of 3rd party libraries: ```Modernizer```, ```underscore.js```, ```backbone.js```
* ESLint and coding standards

## Configuration Management Initiative(CMI)
* [Manage Your Drupal 8 Site Configurations](https://www.adcisolutions.com/knowledge/manage-your-drupal-8-site-configurations?utm_source=PANTHEON_STRIPPED&utm_medium=PANTHEON_STRIPPED&utm_campaign=PANTHEON_STRIPPED&utm_term=PANTHEON_STRIPPED&utm_content=PANTHEON_STRIPPED)  
* [Configuration Management Gotcha's](https://www.freelock.com/blog/john-locke/2016-12/drupal-8-configuration-management-real-world-workflow-and-gotchas)  
* [A Practical Guide to Configuration Management in Drupal 8](https://www.isovera.com/blog/practical-guide-configuration-management-drupal-8?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170817)  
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
* [Site Building Guide](https://www.drupal.org/documentation/build)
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
* [50 Drupal modules every Drupal professional should know about](https://robertroose.com/blog/drupal/50-drupal-modules-every-drupal-professional-should-know-about)
* [27 more Drupal modules every Drupal professional should know about](https://robertroose.com/blog/drupal/27-more-drupal-modules-every-drupal-professional-should-know-about)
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
* Maps  
  * [Maps on your website: how they work in Drupal 8 and 9](https://gole.ms/blog/maps-your-website-how-they-work-drupal-8-and-9)
  * [Simple Google Maps](https://www.drupal.org/project/simple_gmap)
  * [Geolocation Field](https://www.drupal.org/project/geolocation)
    * [Create a Google Map with Location Markers in Drupal 8](https://ostraining.com/blog/drupal/display-map-markers-in-drupal-8-with-geolocation-module/)
  * [Leaflet](https://www.drupal.org/project/leaflet)
    * [Adding Maps to Your Drupal Site](https://youtu.be/u5xXaeh4ngU)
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
  * [Custom Block Deployment Strategies for Drupal 8](https://medium.com/isovera/custom-block-deployment-strategies-for-drupal-8-f8283701b172)
* [Calendar](https://www.drupal.org/project/calendar)
  *  **NOTE:** The Drupal 8 / 9 version of this module seems to have a lot of issues - Use [Fullcalendar View](https://www.drupal.org/project/fullcalendar_view) instead
  * [How to Create a Calendar in Drupal 8](https://www.ostraining.com/blog/drupal/d8-calendar/)
* [Fullcalendar View](https://www.drupal.org/project/fullcalendar_view)
  * [How to Use the Fullcalendar View Module in Drupal 8](https://www.ostraining.com/blog/drupal/how-to-integrate-a-calendar-in-drupal-8/)
  * [Tool to Generate Recurring Event Rule](http://jakubroztocil.github.io/rrule/)
  * [Recurring Event Rule Syntax](https://www.kanzaki.com/docs/ical/rrule.html)
* [How to create a Calendar in Drupal With Views only](https://matthieu.hashnode.dev/how-to-display-a-view-as-a-calendar-in-drupal-89?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_530_04_07_2022)
  * Newer Calendar Module
* [Require Login](https://www.drupal.org/project/require_login)
  * Also check out [User Access Modules for Drupal 8+](https://opensenselabs.com/blog/articles/top10-user-access-modules-drupal8)  
    for other access control modules like [Protected Pages](https://www.drupal.org/project/protected_pages)
* [Smart Date](https://www.drupal.org/project/smart_date)
* [Weight](https://www.drupal.org/project/weight)
  * [ Comparison of Node/Entity Ordering Modules](https://www.drupal.org/node/398508)
* [Allowed Formats](https://www.drupal.org/project/allowed_formats)
* [Field Group](https://www.drupal.org/project/field_group)
  * [How to Display Your Fields Inside Tabs in Drupal 8](https://www.ostraining.com/blog/drupal/group-entity-fields-in-tabs/)
  * [Drupal 8 Field Groups](https://sarahcodes.medium.com/drupal-8-field-groups-45148dc9154e)
* [Media Library Theme Reset](https://www.drupal.org/project/media_library_theme_reset)
* [Field Permissions](https://www.drupal.org/project/field_permissions)
* [Title Field for Manage Display](https://www.drupal.org/project/title_field_for_manage_display)
* [Prepopulate](https://www.drupal.org/project/prepopulate)
* [Linked Field](https://www.drupal.org/project/linked_field)
  * Allows you to link a content field to any destination - destination is specified using a token
* [Formdazzle!](https://www.drupal.org/project/formdazzle)
  * Creates template file suggestions (much more than that provided by Drupal core) for forms and form elements 
  * _**Very useful for theming**_
* [Block field](https://www.drupal.org/project/block_field)
  * [Display Blocks within Content pages using Block Field](https://www.webwash.net/display-blocks-within-content-pages-using-block-field-in-drupal-8/)
* [Configuration Inspector](https://www.drupal.org/project/config_inspector)
* [Site Settings and Labels](https://www.drupal.org/project/site_settings)
* [Logging and alerts](https://www.drupal.org/project/logging_alerts)
* [Feeds](https://www.drupal.org/project/feeds)
  * [Feeds Documentation](https://www.drupal.org/docs/contributed-modules/feeds)
* [Feeds extensible parsers](https://www.drupal.org/project/feeds_ex)
  * [Drupal 8 Feeds Import with External JSON API](https://www.mediacurrent.com/blog/drupal-8-feeds-import-external-json-api)
* [Contact Emails](https://www.drupal.org/project/contact_emails)
* [Symfony Mailer](https://www.drupal.org/project/symfony_mailer)
* [Structure Sync](https://www.drupal.org/project/structure_sync)
  * [How to Export/Import Menus, Custom Blocks & Taxonomies with the Structure Sync Module](https://www.specbee.com/blogs/export-import-menus-customblocks-taxonomies-drupal9-8-structure-sync-module)
* [Menu Import and Export](https://www.drupal.org/project/menu_export)
* [SVG Image Field](https://www.drupal.org/project/svg_image_field)
* [Responsive Theme Preview](https://www.drupal.org/project/responsive_preview)
  * Not as good as using FF or Chrome Dev tool or Wordpress built-in preview feature
* [Linkit](https://www.drupal.org/project/linkit)
  * Provides autocomplete field for links in CKEditor - doesn't allow you to add link attributes (class etc.)
  * Use [Editor Advanced link](https://www.drupal.org/project/editor_advanced_link) module to handle link attributes
* [Same Page Preview](https://www.drupal.org/project/same_page_preview)
* [Entity Type Clone (Role clone also included)](https://www.drupal.org/project/entity_type_clone)
## Planning
_TBD_

# Content / Content Types
* [How to Install CKEditor Plugins in Drupal 8](https://www.ostraining.com/blog/drupal/how-to-install-ckeditor-plugins-in-drupal-8/)
* [Adding CKEditor plugins to Drupal 8](http://activelamp.com/blog/drupal/drupal8-ckeditor-plugin/)
* [Inline Entity Form](https://www.drupal.org/project/inline_entity_form)

## Display and View Modes
* [Display Modes: View Modes and Form Modes](https://www.drupal.org/node/2511722)
* [What are View Modes](https://www.ostraining.com/blog/drupal/what-are-view-modes-in-drupal-8/)

## Content Moderation
* [Easy and Effective Content Moderation](https://www.specbee.com/blogs/content-moderation-drupal-9)
* Enable the ```Workflows``` and ```Content Moderation``` core modules

# Layout Options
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
  * [Build Edge-to-edge Sites using Paragraphs in Drupal 8](https://www.webwash.net/courses/build-edge-edge-sites-using-paragraphs-drupal-8/)

# Content Editor Experience
* [Video | Content Editor Experience](https://youtu.be/5nCmW40XKuo)

## Twig Templates  
* [Twig Templates](https://github.com/raynaldmo/HOWTO/wiki/HOWTO.drupal8_theming#twig-templates)
* Using a custom Twig template for layout gives complete control of the layout - but requires  
theming expertise

## WYSIWYG / CKEditor Templates
_TBD_

## UI Based Layout Options
* Using a UI based Layout tool requires no theming expertise but provides less flexibility than using a 
custom Twig template
* Use a UI based Layout tool  to control the layout of **any** _Entity_
  * Content types
  * Blocks
  * Paragraphs
  * Media Entities (Image, Document etc)
  * Comments
  * Contact Forms
  * Users (under People -> Account Settings)
* [Drupal Gutenberg](https://www.drupal.org/project/gutenberg)
  * [Drupal.org |Gutenberg - User friendly authoring](https://drupalgutenberg.org/)
  * [Drupal.org | Gutenber Editor FAQs](https://www.drupal.org/docs/contributed-modules/gutenberg/faq)
  * [Drupal.org | How to Use Gutenberg Editor](https://www.drupal.org/docs/8/modules/gutenberg/how-to-use-gutenberg-editor)
  * [Gin Gutenberg Integration](https://www.drupal.org/project/gin_gutenberg)
  * [Webwash | Getting Started with Gutenberg (Block Editor) in Drupal (2024)](https://www.webwash.net/getting-started-with-gutenberg-block-editor-in-drupal/#create-gutenberg-blocks)
  * [WebWash - Create Pages using Gutenberg (WordPress Editor) in Drupal 8](https://www.webwash.net/create-pages-using-gutenberg-wordpress-editor-in-drupal/)
  * [OSTraining - Learn the Gutenberg Editor in Drupal](https://www.ostraining.com/class/learn-the-gutenberg-editor-in-drupal/)
  * Gutenberg Notes:
    * Number of available blocks is much less than what Wordpress provides
    * Wordpress has lots of plugins that provide useful blocks - i.e Container block to set section widths.  
    * All of the available Gutenberg blocks can easily be created using CkEditor (for text, headings, list etc) or Paragraphs and / or  
      Layout Builder
    * Lots of Wordpress themes are made for Gutenberg - doesn't appear Drupal has any such themes
      * This means you'll have to fiddle with CSS to get the blocks to look the way you want
    * Gutenberg Cloud is pretty useless as it only has a handful of blocks
    * Layout Builder is in Drupal core which means it will always be supported
    * Wordpress is commited to Gutenberg - it's now the default editor for Wordpress
    * Gutenberg is a module - it's long term commitment in Drupal is a question
    * BOTTOM LINE
      * Wordpress support for Gutenberg is far superior to that of Drupal
      * For Drupal, stick with Layout Builder + Paragraphs
* [Layout Builder](https://www.drupal.org/docs/8/core/modules/layout-builder)
  * [OSTraining | Drupal 8 Layout Builder](https://www.ostraining.com/class/drupal-8-layout-builder/)
  * [Drupalize.me | Learn Drupal's Layout Builder](https://drupalize.me/series/learn-drupals-layout-builder)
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
* [Component Builder](https://www.drupal.org/project/component_builder)
* [Layout Paragraphs](https://www.drupal.org/project/layout_paragraphs)
## CKEditor
* [Buttons not appearing for CKEditor](https://www.drupal.org/project/drupal/issues/2649546)
  * See explanation #4

# Menus
* [How to add a Login / Logout link in Main navigation menu](https://drupal.stackexchange.com/questions/206601/how-to-add-a-login-logout-link-in-main-navigation-menu)
  * Login / Logout links are part of the _User Account Menu_ block
  * Place this block in the desired _Region_
* [How to Set Up Dropdown Menus in Drupal 8](https://www.ostraining.com/blog/drupal/dropdown-menus-drupal-8/)

# Forms
* [Custom Contact Forms](https://www.webwash.net/build-a-blog-in-drupal-8-custom-contact-forms/)
* [How to Create a Contact Form with Webform in Drupal 8](https://www.ostraining.com/blog/drupal/how-to-create-a-contact-form/)
* [Getting Started with Webform in Drupal 8](https://www.webwash.net/getting-started-webform-drupal-8/)
* [A Deep Dive into the Webform Module for Drupal 8/9](https://www.specbee.com/blogs/webform-module-drupal-8-9)
* [Placing the Contact form in a block in Drupal 8](https://www.peacog.com/drupal-blog/placing-contact-form-block-drupal-8)
* [Contact Storage Messages View](https://www.drupal.org/node/2718407)

# Views
* [OsTraining | All the Drupal Views Module Classes](https://www.ostraining.com/drupal-7-classes/views/)
* [Drupalize.me | Views Courses](https://drupalize.me/topic/display-content-views)
* [Custom Sorting in Drupal Tutorial](https://evolvingweb.ca/blog/custom-sorting-drupal-tutorial)
  * Uses [Entityqueue](https://www.drupal.org/project/entityqueue)
* [Custom Sort Drupal Content with the Draggable Views Module](https://www.metaltoad.com/blog/custom-sort-drupal-content-draggable-views-module)
* [How to display a custom block in a view](https://drupal.stackexchange.com/questions/258569/how-to-display-a-custom-block-in-a-view/258573)
* Views is basically a SQL query builder  
* _View Configuration Overview_
  * Select what data to output using a _View Type_
  * Configure how you will output the data using a _Display_
  * Tell Views how to format the data using a _Display Format_

## View Type   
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

## Displays
* Displays is how _**Views**_ presents or "packages" your data  
* Master
  * Useful when you have two or more displays and want to make a change to all of them.
  * This display may be hidden (Can always be set to show via settings (```/admin/structure/views/settings```)
* Page
* Block
* Attachment
  * A view display that is attached to another view display 
  * _**TIP:**_ Check that filters on the _Attachment_ display and display(s) it's attached to are the same
* Embed (new in D8)
  * Used to embed Views output in pages using views_embed_view() function
* Entity Reference (new in D8)
  * [How to Improve the Autocomplete Widget in Drupal 9 Using an Entity Reference View](https://www.youtube.com/watch?v=o7pt4YgANnk)
* Feed
* RSS Feed
* REST Export (new in D8)
* **TIP:** It's better to have separate views with one or two _Displays_ than have a 
single view with lots of _Displays_.

## Display Formats / Row Style
* Tell Views how to _format_ data
* D8 has four built-in Display Formats / Row Styles - modules can add more
* Unformatted List
  * Use if output is to be mainly styled using custom CSS
* HTML List
  * Similar to Unformatted List but output is wrapped in list (ul/ol) tags
* Grid
  * Similar to table but uses CSS (not table tag) to form rows and columns - easier to make responsive
* Table
  * [How to Add Responsive Tables to Content in Drupal 8](https://drupalize.me/blog/201409/how-add-responsive-tables-content-drupal-8)
  * Generates HTML table - can be more difficult to make responsive
* NEW in D10 ! Responsive Grid
  * [Views Responsive Grid added to Drupal 10 core!](https://herchel.com/articles/views-responsive-grid-added-drupal-10-core)
* Display Contents - tells Views what to display
  * Fields 
    * Gives complete control on what will be displayed
  * Content/Entity
    * Uses Drupal's built-in rendering of the entity and content/entity _Display Mode_
  * Search 

## Sorting
* [ Drupal 8 - Views - Sort by taxonomy term name ](https://openwritings.net/pg/drupal/drupal-8-views-sort-taxonomy-term-name)
* Sorting lets you specify the order you want your results to be displayed
* Configure via _SORT CRITERIA_ in Views UI
* Multilevel sort (sort within sorts)
  * For table _Display Format_ use _Grouping_ to group output by a particular sort criteria
* Exposed sort fields
  * Displays sort criteria in a select list for users

## Filtering
* Filters are a way of selecting information when Views creates a query
* Filters map to SQL query 'WHERE' clause
* Configure via FILTER CRITERIA in Views UI
* FILTER GROUPS allow you to use AND/OR logic for filters
  * Go to FILTER CRITERIA -> And/Or Rearrange -> Create new filter group
* For exposed filters use [Better Exposed Filters](https://www.drupal.org/project/better_exposed_filters) for more flexible UI
  * NOTE: For Drupal 9 jQuery UI Touch Punch libary (jquery.ui.touch-punch.min.js) is required   
          Download it (https://github.com/furf/jquery-ui-touch-punch) and place it in the libraries folder (```/libraries```) 
  * [Better Exposed Filters Handbook](https://www.drupal.org/node/766974)

## Contextual Filters
* Filters require the site builder to select the value(s) to filter on and/or expose filter(s) to users  
* This can lead to single view with many displays - each with different filter criteria  
* Using _**Contextual filtering**_ is a better way
* _**Contextual filters are like exposed filters but take the filter value from the page URL**_
  * **TIP:** If filter is an entity reference (e.g taxonomy term) then the URL value is the entity id 
* In addition to using a value in the page URL, contextual filters can use a default value if filter value  
  is not present in the page URL
  * Node/Entity ID if it's a page
  * User ID if it's a logged-in user
  * and more
  * This ability makes contextual filters very useful for displaying views in blocks
    * Blocks can appear on any page and thus aren't tied to a page URL
* Contextual Filter Options
  * What the filter should do if there isn't a value in the URL
  * What the filter should do if value is in URL (includes any default value)
  * Other options that are independent of how the value gets set

## Relationships
* **_Relationships implement SQL JOINs for Views_**
* Relationships come into play when content has an _Entity_ references (user, media, image, file, taxonomy term, other content type etc.)  
* Without a relationship, only the ID of the entity that is referenced can be displayed
* When a _Relationship_ is added, all fields of the related entity become available in the view
* These fields can then be
  * Displayed
  * Used in sorting and filtering
* **TIP**: If a view is going to use an entity reference (e.g taxonomy term etc.) in contextual filter
  * Add entity reference via _Relationship_ first - this will make more fields available for  
    contextual filter
  * Then add/configure contextual filter

## Field Rewrites
* [How to Rewrite the Output of Views Fields in Drupal](https://ostraining.com/blog/drupal/how-to-rewrite-the-output-of-views-fields/)
* In a view, click on a field to bring up modal, open "REWRITE RESULTS" and "REPLACEMENT PATTERNS" drop-downs
* Options
  * Override the output of this field with custom text
    * **TIP:** If you want to use an arbitrary field in a "REPLACEMENT PATTERNS" for the field that's being rewritten, ensure that field appears _before_ the field being rewritten in the FIELDS section of the view
  * Output this field as a custom link - the field to link to any URL (internal or external)
* If-then-else conditional rewrites
  * Use when you'd like to display one of two different fields depending on some condition

## Customizing Views
* These settings are in the middle column settings in _Views_
  * Display(Page, Block, Attachment, Embed) settings
  * Header
  * Footer
  * No Results Behavior
  * Pager

## Advanced View Settings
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
    * For AJAX to work wrapper ```<div>``` in ```views-view.html.twig``` theme template must include certain classes
      * See this issue: [Some of views ajax not working on stable theme](https://www.drupal.org/project/drupal/issues/3060192)
    * [Rendering a View with Ajax in Drupal 8](https://www.thirdandgrove.com/insights/rendering-view-ajax-drupal-8/)
  * Hide attachments in summary
  * Contextual links
  * Use aggregation
  * Query settings
  * Caching
  * CSS class
    * Sets CSS class(es) on the outermost div of a View

## Theming Views
* [Theming Views](https://github.com/raynaldmo/HOWTO/wiki/HOWTO.drupal8_theming#theming-views)

## Views Add-on modules
* [Views Slideshow](https://www.drupal.org/project/views_slideshow)  
* [Views Infinite Scroll](https://www.drupal.org/project/views_infinite_scroll)  
* [Views Accordion](https://www.drupal.org/project/views_accordion)  
* [Views Field View](https://www.drupal.org/project/views_field_view) 
  * Allows you to embed a View as a field in another View 
* [Simple Timeline](https://www.drupal.org/project/simple_timeline)  

# Tokens
* [How to Use Tokens in Drupal Fields](https://ostraining.com/blog/drupal/tokens-in-drupal-fields/)
* To use _Tokens_ - 
  * Enable the core Token module
  * Add and Install [Token Filter](https://www.drupal.org/project/token_filter) contrib module

# File Management
* [Preventing Drupal Headaches! The file field](https://www.acquia.com/blog/preventing-drupal-headaches-file-field)
* [File Upload Secure Validator | Drupal.org](https://www.drupal.org/project/file_upload_secure_validator)
* [File Delete (D8/D9) | Drupal.org](https://www.drupal.org/project/file_delete)
* [Delete Files in Drupal using the File Delete Module - WebWash](https://www.webwash.net/delete-files-drupal-using-file-delete-module/)
  * Using File Delete will only change a file's status to "Temporary" - A subsequent cron run will then actually delete the file
  * To delete a file right away use ```drush entity:delete file <fid>```
  * Also see [Files that have no remaining usages are no longer deleted by default](https://www.drupal.org/node/2891902)
* [How to Replace Files in Drupal - WebWash](https://www.webwash.net/how-to-replace-files-in-drupal/)
* [File (Field) Paths | Drupal.org](https://www.drupal.org/project/filefield_paths)
* [Better File Management for Drupal 8 and Drupal 9 – Part 1](https://www.fourkitchens.com/blog/development/better-file-management-drupal-8-drupal-9-part-1/)
* [Audit Files](https://www.drupal.org/project/auditfiles)
* [Fancy File Delete](https://www.drupal.org/project/fancy_file_delete)

# Media Management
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

## Before Drupal 8.8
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
 
### Manage Images and Videos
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

## After Drupal 8.8
* [D8 Media Core module](https://www.drupal.org/docs/8/core/modules/media)  
* [Learn Drupal 8 Media Module](https://www.ostraining.com/class/learn-drupal-8-media-module/)
* [ Managing Media Assets using Core Media in Drupal 8](https://www.webwash.net/managing-media-assets-using-core-media-in-drupal/)
* [Embedding media with CKEditor 4](https://www.drupal.org/docs/core-modules-and-themes/core-modules/media-library-module/embedding-media-with-ckeditor)
* [Video | The Ultimate Guide to Media Management](https://youtu.be/otq-wvZb8sk)
* Media Management support is now fully in core !
* Install Media and Media Library modules - _**both modules are in core**_
  * Media module replaces Media Entity module
  * Media Library module replaces Entity Browser module
  * Media and Media Library modules together replace the Entity Embed module
* Go to  ```/admin/content/media``` to add media (images, videos, PDF files, etc.)
* Go to  ```/admin/structure/media``` to add new media type

# Image Management
* [Generally recommended image sizes for websites](https://tiny-img.com/blog/best-image-size-for-website/)
* Image Size
  * [Optimizing Images with Drupal 8 Core Features](https://www.agiledrop.com/blog/optimizing-images-drupal-8-core-features)
  * [7 Ways that You Can Reduce Image Size on a Drupal Site](https://www.optasy.com/blog/7-ways-you-can-reduce-image-size-large-scale-drupal-site-lot-images)
  * [Better image optimization in Drupal](https://www.previousnext.com.au/blog/better-image-optimisation-drupal?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20180201)
* Image Cropping
  * [Drupal 8 Image Widget Crop](https://www.youtube.com/playlist?list=PLI6celP4IrvIxFoSGRlsNizmG7NgS2axJ)
  * [Image Cropping in Drupal with the Focal Point Module](https://www.youtube.com/watch?v=VomfkogYOjc)
  * [Using the Focal Point Module for Images in Drupal 8](https://www.ostraining.com/blog/drupal/focal-point/?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171109)  
* Image Effects
  * [Image effects](https://www.drupal.org/project/image_effects)
  * Greatly improves the things you can do to your images within your Drupal image styles
    * See this [readme](https://git.drupalcode.org/project/image_effects/blob/HEAD/README.md#n6) 

## Background Images
* [Background Image Modules](https://www.drupal.org/node/2117599)
* [Field Group Background](https://www.drupal.org/project/field_group_background_image)

## Image Styles
* [Image Styles](https://www.drupal.org/docs/user_guide/en/structure-image-styles.html)
* [Image styles in Drupal](https://mariohernandez.io/blog/image-styles-in-drupal/) 
* [Handling Images in Drupal: Common Mistakes to Avoid](https://www.cmsdrupal.com/blog/handling-images-drupal-common-mistakes-avoid)
* Image styles allow you to upload a single image and display it in several ways
* Each display variation, or _Image Style_, is the result of applying one or more effects to the original image
* Example - you might upload a high-resolution image with a 4:3 aspect ratio, and display it scaled down, 
square cropped, or black-and-white (or any combination of these effects).
* _Image Styles are useful for controlling image file size_
* Scaling an image will automatically reduce its file size
  * Example
    * Original image: 1920x1280 - 4MB file
    * Thumbnail Image: 100x100 - 50K file
    * Article post images: 1200x630 - 1MB file
    * Header Image: 1048x250 - 500K file
* [How To Manage Image Styles for Media in Drupal 8](https://www.ostraining.com/blog/drupal/drupal-8-media-image-styles/)
  * Overview
  * Set up new Image style (ex Gallery (860x500) )
  * Add new Media View Mode (Name it the same as the Image style - Gallery (860x500)
  * Add new CUSTOM DISPLAY SETTING (Event photo) in Media -> Manage display
  * In Content set Media display to Gallery (860x500) Image style
* Using an _Image Style_ with scaled down width and height, will _**significantly reduce the size of a large image**_
  * Example -
    * Add original image to Media Library
      * Original image will be stored in file system - Go to ```admin/content/files```
    * Image Style: _Featured Image (596x436)_, _Scale and Crop_
    * Original image: 3648 × 2432 2.4MB -> 596 x 436 58K
    * Original image: 3781 × 2521 5.5MB -> 596 x 436 61K
    * Original image: 3648 × 2432 2.4MB -> 596 x 436 52kK
    * Add image field (Reference Media - Image) to content
    * In Manage Display, specify View Mode that's mapped to Image style
    * Image will be rendered per Image Style at reduced dimensions and size
* When using Image Styles, use Image Toolkit -> JPEG Quality (```admin/config/media/image-toolkit```)  
to control JPEG image quality. See [Optimizing Images with Drupal 8 Core Features](https://www.agiledrop.com/blog/optimizing-images-drupal-8-core-features)

## Responsive Image Styles
* [Responsive Images (Basic Concepts)](https://github.com/raynaldmo/HOWTO/wiki/HOWTO.front_end_development#responsive-images)
* [Responsive Images (Basic Concepts - Drupal Documentation)](https://www.drupal.org/docs/mobile-drupal-sites/responsive-images)
  * Using responsive images means loading images that have been specifically sized for different screen sizes  
  based on (media query) breakpoints
  * This concept is different from _**fluid**_ images when large images are scaled down with CSS
  * Scaling down an image with CSS just adjusts image dimensions (wxh) based on screen size  
   It doesn't change the image size
  * _**Using Responsive Images adjusts image dimensions (wxh) and image size based on screen size**_
* [Responsive Image Styles](https://www.drupal.org/docs/user_guide/en/structure-image-responsive.html)
  * The Responsive Image module (included in Drupal core) provides responsive image styles  
  * Allows you to configure images that are specifically sized for different screen sizes
  * Useful (for example) to make site load faster on mobile devices because image sizes are optimized for smaller screen
  * A responsive image style is a _**mapping**_ between image styles and breakpoints
  * Breakpoints are the points where a responsive design needs to change in order to respond to  
    different screen sizes
  * Responsive image styles can either work with breakpoints defined in your theme or with breakpoints  
    defined in the responsive image style settings
* [Video - Responsive Images in Drupal 8](https://www.youtube.com/watch?v=OnFqYg2D1is)
* [Responsive Images in D8](https://www.mediacurrent.com/blog/responsive-images-d8)
* [Setup Responsive Images in Drupal 8 - A Step-by-Step Guide](https://www.specbee.com/blogs/setup-responsive-images-drupal-8-step-step-guide)
* [Responsive Images for Media Entities in Drupal 8](https://www.previousnext.com.au/blog/responsive-images-media-entities-drupal-8) 

## Image Sliders
* [Drupal Flex Slider Module](https://www.drupal.org/project/flexslider)
  * [Flexslider](https://woocommerce.com/flexslider/)
* [Drupal Owl Carousel Module](https://www.drupal.org/project/owlcarousel)
  * [Owl Carousel v2](https://owlcarousel2.github.io/OwlCarousel2/index.html)
  * [Owl Carousel v1](https://www.jqueryscript.net/demo/Powerful-Customizable-jQuery-Carousel-Slider-OWL-Carousel/)

## Colorbox
* [Colorbox](https://www.drupal.org/project/colorbox)
* [Colorbox - a jQuery lightbox](https://www.jacklmoore.com/colorbox/) 

# Email Management
* [Sending email from Drupal more reliably](https://www.drupalaid.com/blog/sending-email-drupal-more-reliably)
* [SMTP Authentication Support](https://www.drupal.org/project/smtp)
* [Mail System](https://www.drupal.org/project/mailsystem)
* [Getting Started with Mailchimp in Drupal](https://www.webwash.net/getting-started-with-mailchimp-in-drupal/)
* [Adding a MailChimp Newsletter to Your Drupal Site](https://www.ostraining.com/blog/drupal/adding-mailchimp-newsletter/?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171104)  

# Social Media
* [Social Media Links Block and Field](https://www.drupal.org/project/social_media_links)
  * [Social Media Links Field: views plugin missing](https://www.drupal.org/project/social_media_links/issues/2975770#comment-12652102)
* [AddToAny Share Buttons](https://www.drupal.org/project/addtoany)
* [How to add Social Media Icons to a Drupal 8 Website](https://opensenselabs.com/blog/tech/add-social-media-icon-drupal-8)

# People / Users
* [How to Build User Profiles With Fields in Drupal 8](https://www.ostraining.com/blog/drupal/user-profiles-drupal-8/)
* [User access & authentication modules](https://www.drupal.org/project/project_module?page=1&f%5B0%5D=im_vid_44%3A13028&f%5B1%5D=im_vid_46%3A9988&f%5B2%5D=im_vid_3%3A74&f%5B3%5D=sm_core_compatibility%3A9&f%5B4%5D=sm_field_project_type%3Afull&f%5B5%5D=bs_project_release_has_full%3Atrue&f%5B6%5D=sm_field_security_advisory_cover%3Acovered&text=&solrsort=iss_project_release_usage%20desc&op=Search)
* [Password Eye](https://www.drupal.org/project/password_eye)
* [Remove User Name](https://www.drupal.org/project/remove_username)
* [Registration Confirm Email Address](https://www.drupal.org/project/reg_confirm_email)
* [Multiple Registration](https://www.drupal.org/project/multiple_registration)
* [Rename Admin Paths](https://www.drupal.org/project/rename_admin_paths)
* [Redirect after login](https://www.drupal.org/project/redirect_after_login)
* [Mail Login](https://www.drupal.org/project/mail_login)

# Search
* [Building amazing searches with Search API](https://youtu.be/ZVuR9QTBAGY)  
* [Drupal 8 Module of the Week: Search API](https://dev.acquia.com/blog/drupal-8-module-of-the-week/drupal-8-module-of-the-week-search-api/29/03/2016/10201)  
* [How to Implement Faceted search with Solr in Drupal 8](http://valuebound.com/resources/blog/how-to-implement-faceted-search-solr-drupal-8?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  
* [Search Pages in Drupal](https://www.webwash.net/drupal/search-pages-drupal/)  
* [Search (drupalize.me)](https://drupalize.me/topic/search)  
* [How to Configure Drupal 8 Text Search to Return Better, More Intuitive Search Results](https://medium.com/@easternstandard/how-to-configure-drupal-8-text-search-to-return-better-more-intuitive-search-results-fe0a78136ad7)

## Core Search
* [Search Pages in Drupal](https://www.webwash.net/drupal/search-pages-drupal/)
* [How to Create a Search Page in Drupal 8](https://www.webwash.net/how-to-create-a-search-page-in-drupal-8/)
* Search page configuration is located at ```admin/config/search/pages```
* Drupal creates two search pages by default ```search/node``` and ```search/user```

## Search API
* [Search, Search API and Theming Search Results](https://subscription.packtpub.com/book/web_development/9781782168737/11)

## Facets
* [Drupal 8: Search Facets Setup](https://patrickmichael.co.za/drupal-8-search-facets-setup)
* [Facets always return lowercase](https://www.drupal.org/project/facets/issues/3063406)

# Configuration Management
* [Configuration Split](https://www.drupal.org/project/config_split)
  * [Set up and Use Configuration Split Module](https://drupalize.me/tutorial/set-and-use-configuration-split-module?p=2458)
* [Config Ignore](https://www.drupal.org/project/config_ignore)
  * [Allow to configure different behaviors](https://www.drupal.org/project/config_ignore/issues/3223748)
* [Video | Advanced Configuration Management in Drupal 8](https://youtu.be/x2kYZhgUSU0)
* [Config Ignore Auto](https://www.drupal.org/project/config_ignore_auto)
* [Config Ignore Auto: How To Change Drupal 8 Configuration (Without Bugging A Developer)](https://brooks.digital/articles/config-ignore-auto-how-to-change-drupal-8-configuration-without-bugging-a-developer/)
* [Advanced Drupal 8 Configuration Management (CMI) Workflows](https://www.liip.ch/en/blog/advanced-drupal-8-cmi-workflows)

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
# Cron
* [Setting up cron (D7)](https://www.drupal.org/docs/7/setting-up-cron)  
* [Cron automated tasks](https://www.drupal.org/docs/8/cron-automated-tasks)
* Cron is a daemon that executes commands at specified intervals. These commands are called "cron jobs"
* D7 and D8 implement _"Poor man's cron"_ where cron jobs are triggered when users visit your site
  * Usually it's better to run the cron daemon on web server
* Out of the box Drupal Cron doesn't support running individual cron jobs use [Ultimate Cron](https://www.drupal.org/project/ultimate_cron) for this functionality

# Security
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

## Private File System
* See [Drupal file upload by anonymous or untrusted users into public file systems](https://www.drupal.org/psa-2016-003) Private File System use case
* Set private file system path in site ```settings.php``` file
* Path  must exist outside of your web root directory (```web```) 
```
$settings['file_private_path'] = $app_root . '/../private';
```

# GDPR & Cookie Banner
* [GDPR in the US: Requirements for US Companies](https://termly.io/resources/articles/gdpr-in-the-us/)
* [How to Display a  GDPR Cookie Compliance Banner in a Drupal 8 Site](https://www.ostraining.com/blog/drupal/display-cookie-compliance-banner/)
* The General Data Protection Regulation (GDPR) is an EU-wide regulation that came into effect in May 2018.
* GDPR controls how companies and other organizations handle personal data.
* It is the most significant initiative on data protection in 20 years and has major implications  
for any organization in the world, serving individuals from the European Union

# Drupal Multisite
* [Multisite Drupal](https://www.drupal.org/docs/multisite-drupal)
* [Drupal 8: Multi-Site Configuration With Configuration Split](https://www.hashbangcode.com/article/drupal-8-multi-site-configuration-configuration-split)
* [Config Split: A Guide to Conditional Configuration in Drupal 9](https://mikemadison.net/blog/2020/8/5/config-split-a-guide-to-conditional-configuration-in-drupal-9)

# Drupal Remote Dashboard
* [Drupal Remote Dashboard](https://www.drupal.org/project/drd)
* [Drupal Remote Dashboard Documentation](https://www.drupal.org/docs/contributed-modules/drupal-remote-dashboard)
* **NOTE:** Before adding a _core_, a Key an Encryption Method and an Encryption profile must be setup
* See Instructions in:
  * [Encrypt](https://www.drupal.org/project/encrypt)
  * [Key](https://www.drupal.org/project/key)
  * [Real AES](https://www.drupal.org/project/real_aes)
* DRD Agent must be installed on all sites to be monitored

# Drupal Development and Tools

# Drupal Composer
* [Drupal Composer](http://drupal-composer.org/)  
* [Using Composer](https://www.drupal.org/docs/develop/using-composer)  
* [Tips for Managing Drupal 8 projects with Composer](https://www.jeffgeerling.com/blog/2017/tips-managing-drupal-8-projects-composer)  
* [Composer and Drupal are still strange bedfellows](https://www.jeffgeerling.com/blog/2017/composer-and-drupal-are-still-strange-bedfellows)  
* [Drupal 8 Composer Best Practices](https://www.lullabot.com/articles/drupal-8-composer-best-practices?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  
* [Deploying a Composer-managed Drupal application to a hosting environment.](https://drupalize.me/tutorial/deploy-hosting-environment?p=3233)
* [Commit your Composer-managed files to version control ](http://www.noreiko.com/blog/commit-your-composer-managed-files-version-control)
* [Using Composer to debug issues updating Drupal core](https://previousnext.com.au/blog/using-composer-debug-issues-updating-drupal-core?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170817)  
* [THE SPECIAL CASE OF THE “DEV” STABILITY FLAG: FUNTIMES WITH COMPOSER!](https://blog.kalamuna.com/news/special-case-dev-stability-flag-funtimes-composer?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171104)  
* [DRUPAL COMPOSER RECIPES](https://www.amazeelabs.com/en/drupal-composer-recipes)  
* [Updating drupal/core with Composer - but Drupal core doesn't update](https://www.jeffgeerling.com/blog/2018/updating-drupalcore-composer-drupal-core-doesnt-update?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_332_03_29_2018)  
* [USING `COMPOSER OUTDATED` TO MANAGE DRUPAL DEPENDENCIES](https://chromatichq.com/blog/using-composer-outdated-manage-drupal-dependencies?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_332_03_29_2018)  

## Version patterns
* Latest stable version that is greater than or equal to 1.0
  * Use ^1.0
* Always dev version (ignore stable versions)
  * Use 1.x-dev
* Exact version
  * Use 1.14 etc.

## Caret (^) vs Tilde (~)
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

## Adding a New Module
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
## Updating Modules
* See what modules need updating
```
composer outdated "drupal/*"
```
* Update those specific modules
```
composer update drupal/<module> --with-all-dependencies --dry-run
composer update drupal/<module> --with-all-dependencies
OR
composer update "drupal/*" --with-all-dependencies --dry-run
composer update "drupal/*" --with-all-dependencies
...
drush updbst
drush updb
drush cst
drush cex
drush cr
```
## Removing Modules
```
# Un-install module first
drush pmu -y modulename

# Remove module and module dependencies from composer.json composer.lock and filesystem
composer remove drupal/modulename
```

## Development Dependencies
```bash
# Use --dev flag. Module will be put in require-dev section
composer require --dev drupal/modulename

# When deploying code to production use --no-dev flag
composer install --no-dev
```

## Patching Modules
* [cweagans / composer-patches](https://github.com/cweagans/composer-patches)
* [Composer Patches](https://docs.cweagans.net/composer-patches/)
* [How to apply a patch in Drupal](https://gorannikolovski.com/blog/how-to-apply-a-patch-in-drupal)
* Steps
  * Check that ```cweagans/composer-patches``` is installed
    * If not install as follows: ```composer require cweagans/composer-patches:~1.0```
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
        "composer-exit-on-patch-failure": true,
    },
    "require-dev": {
        "drupal/devel": "^4.1"
    }
    ...       
```
## Regenerate Lock File
* Validate ```composer.json``` file
```
composer validate
```
* After updating a module with composer update drupal/modulename --with-dependencies
```
composer update nothing OR
composer update --lock
```
## Composer prohibits
* [How to identify what is preventing Composer from installing latest version of a package?](https://stackoverflow.com/questions/45386572/how-to-identify-what-is-preventing-composer-from-installing-latest-version-of-a)
```
composer prohibits drupal/core 10.0.0
```
## Updating Drupal Core
* [Drupal Core Release Schedule](https://www.drupal.org/about/core/policies/core-release-cycles/schedule)
* [Releases for Drupal Core](https://www.drupal.org/project/drupal/releases)
* [Updating Drupal core via Composer](https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer)
* [The Ultimate Guide to drupal/core-* packages](https://gorannikolovski.com/blog/ultimate-guide-drupal-core-packages#drupal-core-dev)
* Drupal patch releases (9.2.x -> 9.2.y) occur every month
* Drupal minor releases (9.2.x -> 9.3.0) occur every six months
* Check to see latest release
  * ```composer outdated "drupal/*"```
* Update to _**latest stable release**_
```
composer update drupal/core "drupal/core-*" --with-all-dependencies --dry-run
composer update drupal/core "drupal/core-*" --with-all-dependencies
drush cex
drush cr
```
* Update to _**a specific release**_
```
# Standard release
composer require drupal/core-recommended:8.9.16 drupal/core-composer-scaffold:8.9.16 --update-with-all-dependencies --dry-run
composer require drupal/core-recommended:8.9.16 drupal/core-composer-scaffold:8.9.16 --update-with-all-dependencies

# dev release
composer require drupal/core-recommended:8.9.x-dev --update-with-all-dependencies --dry-run
composer require drupal/core-recommended:8.9.x-dev --update-with-all-dependencies
```

# Site Update Workflow
* Check [Change records for Drupal core](https://www.drupal.org/list-changes/drupal)
* [Deprecated and obsolete extensions](https://www.drupal.org/node/3223395)
* For major updates see [Lenient Composer Plugin](https://github.com/mglaman/composer-drupal-lenient)

## On Local Site
* Go to ```admin/reports/updates``` to view Available updates
* _**CHECK FOR PATCHES**_ in ```composer.json``` - see if core or module update addresses a patch
  * Update ```composer.json``` (remove patch etc.) if necessary
* _**CHECK**_ if dev releases have an official release
* _**CHECK FOR PATCHES**_ ```patches/``` directory for any local patches that maybe affected by update
* Run
  * ```git status```
  * ```drush cst```
  * ```drush updbst```
* Review and resolve uncommitted files, configuration mismatches and any oustanding database updates
* Run ```composer outdated "drupal/*"``` - should show outdated Drupal core and modules
* Go to [Drupal core releases](https://www.drupal.org/project/drupal/releases/)
  * Click on link of desired core release
  * Follow _Install_ directions for updating Drupal core
  * e.g ```composer require drupal/core-recommended:9.4.5 drupal/core-composer-scaffold:9.4.5 drupal/core-project-message:9.4.5 --update-with-all-dependencies --dry-run```  
    ```composer require drupal/core-recommended:9.4.5 drupal/core-composer-scaffold:9.4.5 drupal/core-project-message:9.4.5 --update-with-all-dependencies```
* Run ```composer outdated "drupal/*"``` - only outdated modules should show up
* Update outdated modules
```
composer update "drupal/*" --with-all-dependencies --dry-run
composer update "drupal/*" --with-all-dependencies 
```
* Run
  * ```drush updbst```
  * ```drush updb```
  * ```drush cr```
* Test that site works ok
* Run 
  * ```drush cst```
  * ```drush cex```
* Check if ```web/robots.txt``` should be reverted
  * Also see [drupal-scaffold composer append robots.txt](https://drupal.stackexchange.com/questions/309198/drupal-scaffold-composer-append-robots-txt) 
* Commit code to git
* * **Backup site database**
* Be careful exporting custom blocks !
  * See thread [How to fix a broken or missing block?](https://drupal.stackexchange.com/questions/254852/how-to-fix-a-broken-or-missing-block/254853)
* Use [Recreate Block Content](https://www.drupal.org/project/recreate_block_content) module to recover custom blocks

## On Production (or Staging) Site
1. ```git pull```
2. ```drush updb -y```
3. ```drush cim -y```
*  It appears using the UI is more reliable - Go to ```admin/config/development/configuration``` ->  _Import configuration_
4. ```drush cr``` _**OR**_ go to ```admin/config/development/performance``` -> _Clear all caches_
* _**OR**_ instead of Steps 1 -4,  Run ```drush deploy```
  * See [Drush deploy command](https://www.drush.org/latest/deploycommand/)
* Fix for ```Message: Module <module_name> has an entry in the system.schema key/value storage, but 
is missing from your site. More information about this error```
* From command line:
```
 echo '\Drupal::keyValue("system.schema")->delete("module_name");' | drush php-script -
```
* Also see https://www.drupal.org/node/3137656
* [How do I fix a "Mismatched entity and/or field definitions" error on my configuration?](https://drupal.stackexchange.com/questions/198628/how-do-i-fix-a-mismatched-entity-and-or-field-definitions-error-on-my-configur)

## Content
* Use rsync script

# Drupal Console
* [Drupal Console Documentation](https://drupalconsole.com/docs/en/getting/composer) 
* [Learning Drupal 8 using Drupal Console](https://drupalize.me/blog/201507/learning-drupal-8-boilerplate-code)  
* [Introduction to Drush and Drupal Console](https://pantheon.io/introduction-drush-and-drupal-console)
* Latest fixes: https://github.com/hechoendrupal/drupal-console/releases/tag/1.9.9  

# Drush
* [Drush.org](https://www.drush.org/latest/)
* [Drush - GitHub](https://github.com/drush-ops/drush)  
* [Drush  - GitHub/releases](https://github.com/drush-ops/drush/releases)  
* [Drush Site Aliases (D8+)](https://drupalize.me/tutorial/drush-site-aliases?p=2458)
* [Drush aliases (D6/D7)](https://github.com/drush-ops/drush/blob/master/examples/example.aliases.drushrc.php)  
* [Switching Drush Versions](https://www.lullabot.com/articles/switching-drush-versions)
* [Debugging Drush commands with Xdebug and PHPStorm](https://www.lullabot.com/articles/debugging-drush-commands-with-xdebug-and-phpstorm) 
* [Learn Drush: The Drupal Shell](https://drupalize.me/series/learn-drush-drupal-shell) 

## Drush Scripts
* Use drush php-script command (alias drush scr)
```
# cat error.php
#!/usr/bin/env drush
<?php
\Drupal::logger('system')->error('Test error message')

# Execute script
drush <optional-site-alias> scr error --script-path=/var/www/html/drush-scripts
```
## Export Site Database
```
# run from site <project_root> e.g public_html/
drush sql:dump --gzip --result-file=../Development/db/08-01-2021.sql
```
## Import Site Database
``` bash
# run from site <project_root> e.g public_html/
# drop existing database
drush sql-drop

# create new database (if necessary)
drush sql-create

# import database
gunzip -c Development/db/08-27-2021.sql.gz | ddev drush sqlc

```
##  Export / Import Archive
``` bash
drush ard --destination=Development/backups/08-01-2021-backup.tar --tar-options="--exclude=.git"
```
## Restore archive
```
drush archive-restore Development/backups/08-01-2021-backup.tar --destination="<project_root>" --overwrite --db-url=mysql://<db_user>:<db_passwd>@localhost/<db_name>
```




