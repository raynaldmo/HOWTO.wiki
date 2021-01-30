Table of Contents  
=================  
  
   * [Distributions](#distributions)  
   * [Site Building](#site-building)  
            * [Sample sites](#sample-sites)  
      * [Site Building Steps](#site-building-steps)  
      * [Plan](#plan)  
      * [Install](#install)  
      * [Content Types](#content-types)  
            * [View Mode](#view-mode)  
               * [Resources](#resources)  
      * [Extend](#extend)  
         * [Search](#search)  
         * [Cron](#cron)  
            * [Resources](#resources-1)  
      * [Layout Options](#layout-options)  
            * [Resources](#resources-2)  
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
         * [Cool Views Add-on modules](#cool-views-add-on-modules)  
      * [Content Moderation](#content-moderation)  
      * [Media Management](#media-management)  
               * [Resources](#resources-3)  
         * [Manage images and videos](#manage-images-and-videos)  
               * [Resources](#resources-4)  
      * [Image Management](#image-management)  
      * [Email Management](#email-management)  
               * [Resources](#resources-5)  
      * [People](#people)  
      * [Manage](#manage)  
      * [Search](#search-1)  
         * [Useful Modules](#useful-modules)  

# Drupal 8 Site Building
## Distributions
* [Droopler](https://www.droptica.com/droopler/)

## Resources
* [WebWash](https://www.webwash.net/)  
* [Guardr for Drupal 8: Meeting Enterprise Security Requirements](https://www.mediacurrent.com/blog/guardr-drupal-8-meeting-enterprise-security-requirements?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170518)  
* [The Right Tool for the Job: Content Layout in Drupal 8](https://www.youtube.com/watch?v=r7BpRRgdnqo)  
* [Best Practice Site Architecture in D8](https://pantheon.io/resources/best-practice-drupal-8?utm_medium=Online%20Advertising&utm_source=Weekly%20Drop&utm_content=Drupal%208%20Webinar&utm_ad_group_name=Text&utm_campaign=2018%20Weekly%20Drop)  
* [Page Builder Tools in Drupal 8.5](https://www.ostraining.com/blog/drupal/drupal-85/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_328_03_01_2018)  
* [How to Create a Private, Online Drupal Environment](https://www.ostraining.com/blog/drupal/drupal-8-private-online-development/)  
* [Drupal 8 Modules You Can't Live Without](https://evolvingweb.ca/blog/drupal-8-modules-you-cant-live-without) 

## Sample Sites
* [d8tours](https://bitbucket.org/raynaldmo/d8tours)

## Site Building Steps
* (Use d8sites.local multisite project)
* Plan
* Install
* Content
* Extend
* Layout
* People
* Manage

## Plan
_TBD_

## Install
* [Installing Drupal](https://www.drupal.org/docs/installing-drupal)
* [A Guided Tour of Drupal's Settings.php](https://www.ostraining.com/blog/drupal/settings-php/)
* Use composer to download code
* [Using Composer to Install Drupal and Manage Dependencies](https://www.drupal.org/docs/develop/using-composer/using-composer-to-install-drupal-and-manage-dependencies)
* _**Note:**_ If using MAMP-Pro for local development be sure to set ```"Run server as: User <user_name>```
otherwise file permissions errors will occur during installation
* Install site by pointing browser to ```<site_name>.local/install.php``` ex: ```d8sites.local/install.php```
* After installation is complete, ```<site_directory>/web/sites/default/settings.php``` file
should have been created
* If for some reason settings.php file is NOT created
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
* Install drupal console
```
composer require drupal/console:~1.0 --prefer-dist --optimize-autoloader
```

## Installation Profiles
* [DRUPAL 8 INSTALLATION PROFILES](https://www.adcisolutions.com/knowledge/drupal-8-installation-profiles)  
* [How to Write a Drupal 8 Installation Profile](https://www.drupal.org/docs/8/creating-distributions/how-to-write-a-drupal-8-installation-profile#info)  

## Content
### Content Types
_Overview_
_Terminology_
#### View Mode

##### Resources
[Inline Entity Form](https://www.drupal.org/project/inline_entity_form)

## Extend
***
### Search


### Cron
* Cron is a daemon that executes commands at specified intervals. These commands are called "cron jobs"
* D7 and D8 implement _"Poor man's cron"_ where cron jobs are triggered when users visit your site
  * Usually it's better to run the cron daemon on web server
* Out of the box Drupal Cron doesn't support running individual cron jobs use [Ultimate Cron](https://www.drupal.org/project/ultimate_cron) for this functionality

#### Resources
[Setting up cron (D7)](https://www.drupal.org/docs/7/setting-up-cron)  
[Cron automated tasks](https://www.drupal.org/docs/8/cron-automated-tasks)

## Layout Options
_**Drupal Layout System Fundamentals**_
  * Consists of themes and modules
  * Theme define _regions_.
  * _Blocks_ are then placed in these regions.
* Blocks
  * [Block Visibility Groups](https://www.drupal.org/project/block_visibility_groups)
* [Context](https://www.drupal.org/project/context)  
  * Allows you to manage contextual conditions and reactions for different portions of your site.
* [Panels](https://www.drupal.org/project/panels)  
  * Allows creation of customized layouts. It's a drag and drop content manager that lets you visually design a layout and place content within that layout.
  * Panels is an API and requires an implementing module (_Page Manager_ or _Panelizer_)
* [Page Manager](https://www.drupal.org/project/page_manager)  
  *  Enables the creation of new pages, and allows placing blocks within that page.
* [Panelizer](https://www.drupal.org/project/panelizer)  
  * Allows you to use panels on any _Entity_ type
* [Display Suite](https://www.drupal.org/project/ds)  
  * Allows you to take full control over how your content is displayed using a drag and drop interface. Arrange your nodes, views, comments, user data etc. the way you want.
* [Paragraphs](https://www.drupal.org/project/paragraphs)  
  * [Flexible Page Layouts and Elements with Paragraphs](https://www.youtube.com/watch?v=7R4Hsf19wCU)  
  * [Paragraphs in Drupal 8](https://www.youtube.com/watch?v=ZkK_w4C2nU4)  
* WYSIWYG / CKEditor templates
* Twig templates


#### Resources
[How to Implement Layouts using Bootstrap Layouts in Drupal 8](https://www.webwash.net/implement-bootstrap-layouts-drupal-8/)  
[New in core: a layout builder for Drupal 8.5.0](https://www.previousnext.com.au/blog/new-core-layout-builder-drupal-850)  

## Views
***
Views is basically a SQL query builder  
_View Configuration Overview_
* Select what data to output using a _View Type_
* Configure how you will output the data using a _Display_
* Tell Views how to format the data using a _Display Format_

#### View Type   
View Type selects what Views is building a list of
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
* **Tip:** If your view will use _Relationships_, use _View Type_ that has references to other entities, rather than the View Type that has references to it. This will generate more efficient SQL queries.

#### Displays
Displays is how Views presents or "packages" your data  
* Master
  * Useful when you have two or more displays and want to make a change to all of them.
  * This display may be hidden (Can always be set to show via settings (/admin/structure/views/settings)
* Page
* Block
* Attachment
  * A view display that is attached to another view display
  * Examples
    * d8md8v.dev - Available Property Listing (see Selectable Pages and Attachment _Displays_) 
  * **TIP:** 
    * Check that filters on the _Attachment_ display and display(s) it's attached to are the same
* Embed (new in D8)
  * Used to embed Views output in pages using views_embed_view() function
* Entity Reference (new in D8)
* Feed
  * RSS Feed
* REST Export (new in D8)

* **Tip:** It's better to have separate views with one or two _Displays_ than have a single view with lots of _Displays_.

#### Display Formats
Tell Views how to _format_ data. D8 has four built-in Display Formats - modules can add more
* Unformatted List
  * Use if output is to be mainly styled using custom CSS
* HTML List
  * Similar to Unformatted List but output is wrapped in list (ul/ol) tags
* Grid
  * Similar to table but uses CSS (not table tag) to form rows and columns - easier to make responsive
* Table
  * Generates HTML table - can be more difficult to make responsive
  * See [How to Add Responsive Tables to Content in Drupal 8](https://drupalize.me/blog/201409/how-add-responsive-tables-content-drupal-8)  

* Display Contents - tells Views what to display
  * Fields 
    * Gives complete control on what will be displayed
  * Content/Entity
    * Uses Drupal's built-in rendering of the entity and content/entity _Display Mode_
  * Search 

#### Sorting and Filtering
Sorting lets you specify the order you want your results to be displayed
* Configure via _SORT CRITERIA_ in Views UI
* Multilevel sort (sort within sorts)
  * For table _Display Format_ use _Grouping_ to group output by a particular sort criteria
* Exposed sort fields
  * Displays sort criteria in a select list for users

Filters are a way of selecting information when Views creates a query
* Filters map to SQL query 'WHERE' clause
* Configure via FILTER CRITERIA in Views UI
* Compound (AND/OR logic) filters can be configured
* For exposed filters use [Better Exposed Filters](https://www.drupal.org/project/better_exposed_filters) for more flexible UI


#### Contextual Filters
Filters require the site builder to:
* Select the value(s) to filter on and/or expose filter(s) to users  

This can lead to single view with many displays - each with different filter criteria  

* Using _Contextual filtering_ is a better way.
* Contextual filters are like exposed filters but take the filter value from the URL
* **TIP:**
  * If filter is an entity reference (e.g taxonomy term) then URL value is the entity id 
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

#### Relationships
* **_Relationships implement SQL JOINs for Views_**
* Relationships come into play when content has _Entity_ references (taxonomy terms included)  
* Without a relationship, only the ID of the entity that is referenced can be displayed.  
* When a _Relationship_ is added, all fields of the related entity become available in the View for:
  * Displaying as fields
  * Sorting 
  * Filtering

**TIP:**
If a view is going to use an entity reference (e.g taxonomy term) in contextual filter.
* Add entity reference via _Relationship_ first - this will make more fields available for  
contextual filter
* Then add/configure contextual filter

#### Field Rewrites
* In a view, click on a field to bring up modal, open "REWRITE RESULTS" and "REPLACEMENT PATTERNS" drop-downs
* Options
  * Override the output of this field with custom text
    * **TIP:** If you want to use an arbitrary field in a "REPLACEMENT PATTERNS" for the field that's being rewritten, ensure that field appears _before_ the field being rewritten in the FIELDS section of the view
  * Output this field as a custom link - the field to link to any URL (internal or external)

* If-then-else conditional rewrites
  * Use when you'd like to display one of two different fields depending on some condition

#### Customizing Views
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



### Cool Views Add-on modules
[Views Slideshow](https://www.drupal.org/project/views_slideshow)  
[Views Infinite Scroll](https://www.drupal.org/project/views_infinite_scroll)  
[Views Accordion](https://www.drupal.org/project/views_accordion)  
[Views Field View](https://www.drupal.org/project/views_field_view)  
[Simple Timeline](https://www.drupal.org/project/simple_timeline)  


## Content Moderation
[Drupal 8 Content Workflows](subscription_terms_email_view.feature)  

## Media Management
***
##### Resources
[D8 Media Initiative](https://www.drupal.org/project/ideas/issues/2825215)  
[D8 Media Core module](https://www.drupal.org/docs/8/core/modules/media)  
[How to Use the New Media Features in Drupal 8.4](https://www.ostraining.com/blog/drupal/media-drupal-8/)  

* Traditionally Drupal has been weak when it comes to Media Management and has left it  
to contrib modules to handle media assets. 
* Most used D7 contrib modules are 
  * [Media](https://www.drupal.org/project/media)  
  * [Scald: Media Management made easy](https://www.drupal.org/project/scald)  
  * Configuring either of the above modules isn't straightforward
* D8 ships with built-in Media Management
* Media module maintainers are working together to bring a unified Media Management solution for D8
* D8 Media module (vs D7 version) has been architected into smaller components
* D8 Media Management components
  * [Media entity](https://www.drupal.org/project/media_entity)  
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
    * When embedding an entity (content) via WYSIWYG, brings up a modal or iFrame to browse and select entities
    *  See [Browse Assets using Entity Browser](http://courses.webwash.net/courses/157205/lectures/2806422)  
  * [Entity Embed](https://www.drupal.org/project/entity_embed)
    * D8 core comes with basic support for only embedding images via WYSIWYG editor
    * Entity Embed and URL Embed allow _any_ entity (nodes, taxonomy terms, comments, users, profiles, forms, media entities, Tweets, Facebook posts) to be embedded within WYSIWYG editor text area
    * Entity Embed + URL Embed provide a standardized solution for embedding any entity or remote URL content
    * Creates Embed button in WYSIWYG editor toolbar
 
### Manage images and videos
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

##### Resources
[Media](https://www.drupal.org/project/media)  
[Drupal Media](https://github.com/drupal-media)  
[How to Manage Media Assets in Drupal 8](https://www.webwash.net/manage-media-assets-drupal-8/)  
[How to Embed Just About Anything in Drupal 8 WYSIWYG with Entity Embed and URL Embed](https://www.lullabot.com/articles/how-to-embed-just-about-anything-in-drupal-8-entity-embed-url-embed)  
[Reusable Images and Files with Media Bundles in Drupal 8](https://www.ostraining.com/blog/drupal/media-bundles/)  
[Select Embeddable Media Assets in Drupal 8 with Entity Browser](https://www.ostraining.com/blog/drupal/select-embeddable-media/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_321_01_11_2018)  
[Managing Media Assets using Core Media in Drupal 8](https://www.webwash.net/managing-media-assets-using-core-media-in-drupal-8/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_339_05_17_2018)  

## Image Management
[Using the Focal Point Module for Images in Drupal 8](https://www.ostraining.com/blog/drupal/focal-point/?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171109)  
[Better image optimisation in Drupal](https://www.previousnext.com.au/blog/better-image-optimisation-drupal?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20180201)  
[How to Set Up Responsive Images in Drupal 8](https://www.prometsource.com/blog/how-set-responsive-images-drupal-8)  


## Email Management

##### Resources
[Adding a MailChimp Newsletter to Your Drupal Site](https://www.ostraining.com/blog/drupal/adding-mailchimp-newsletter/?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171104)  

## People
_TBD_

## Manage
_TBD_

## Search
[Building amazing searches with Search API](https://youtu.be/ZVuR9QTBAGY)  
[Drupal 8 Module of the Week: Search API](https://dev.acquia.com/blog/drupal-8-module-of-the-week/drupal-8-module-of-the-week-search-api/29/03/2016/10201)  
[How to Implement Faceted search with Solr in Drupal 8](http://valuebound.com/resources/blog/how-to-implement-faceted-search-solr-drupal-8?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  
[Search Pages in Drupal](https://www.webwash.net/drupal/search-pages-drupal/)  
[Search (drupalize.me)](https://drupalize.me/topic/search)  

### Useful Modules
[Scheduled Updates](https://www.drupal.org/project/scheduled_updates)  
[How to Add Menus using Toolbar Menu in Drupal 8](https://www.webwash.net/how-to-add-menus-using-toolbar-menu-in-drupal-8/?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_338_05_10_2018)  