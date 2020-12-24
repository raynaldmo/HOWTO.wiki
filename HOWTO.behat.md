## Behavior Driven Development (BDD)
***
### Resources
[Test-Driven PHP](https://code.tutsplus.com/series/test-driven-php--net-27482)  

* Behavior Driven Development (BDD) is a set of software engineering practices
  * Designed to help teams build and deliver higher quality software faster
  * Draws on Agile and lean practices including, in particular, Test-Driven Development (TDD) and Domain-Driven Design (DDD)
* BDD Principles (Think first, then code !)  
  * Write the behavior for a feature first
  * Code until the behavioral tests pass

* Two types of BDD
  * Story - done with Behat and functional tests
  * Spec - done with PHPSpec and unit tests

* 4 Steps in BDD
  * Define business value of all big features
  * Prioritize features
  * Break feature down into user stories
  * Write code for the feature

* Describe Behavior 
  * Use Gherkin 
  * Gherkin is a declarative, business readable, domain specific language created especially for behavior descriptions
  * Serves as project documentation as well as project automated tests

* Writing Features
  * Each feature is written in a separate *.feature file
  * Each *.feature file consists of
    * A Feature clause
    * One or more Scenario clauses
    * Each Scenario clause consists of "Steps"

```gherkin
# Feature clause anatomy
Feature: Feature name
  # Business value
  # Business value is subjective - forget about the technology and 
  # instead think about the problem that your user role  
  # wants to solve.
  In order to realize some business value
  # role
  As an <user-role> user
  I want to <gain some beneficial outcome>
```

* Writing Scenarios
* Scenario Steps
  * _Given_ - put the system in a known state before the user (or external system) starts interacting with the system 
  * _When_ - describe the key action the user performs
  * _Then_ - describe the outcome the user can observe (a message, an output, a report etc.)
  * _And & But_ - use with Given and When steps to specify more conditions

* Feature examples

```gherkin
# homepage.feature
Feature: Home Page
Tests the home page

Scenario: View home page
  Given I am on "/"
  Then I should see "Welcome to behat"
# Given - Precondition
# When - User action
# Then - Testable outcome
# Each of the above keywords is a "step"
# Each step maps to a function/method called a "step definition"

# authentication.feature
Feature: Authentication
  # Business value
  In order to gain access to the management area
  # role
  As an admin user
  I need to be able to login and logout
```

## Behat & Mink
***
### Resources
[behat.org](http://docs.behat.org/en/latest/)  
[Welcome to the Mink documentation](http://mink.behat.org/en/latest/)  
[Behat + Selenium2 / Webdriver](https://michaelheap.com/behat-selenium2-webdriver/)  
[Behat: A PHP-Based Framework for Behaviour-Driven Development](https://dzone.com/articles/behat-a-php-based-framework-for-behaviour-driven-d)  
[Behat/WebApiExtension](https://github.com/Behat/WebApiExtension)  
[Using Behat in PhpStorm](https://blog.jetbrains.com/phpstorm/2014/07/using-behat-in-phpstorm/)  
[Confluence - Using Behat in PhpStorm](https://blog.jetbrains.com/phpstorm/2014/07/using-behat-in-phpstorm/)  
[Debugging PHP CLI scripts with PhpStorm](https://confluence.jetbrains.com/x/sChqAw) 

* Behat is a BDD framework written in PHP
  * Can be used to test web and non-web apps
* Mink is a PHP library/framework for testing web apps
  * Features
    * Lets you take command of a browser
    * Surf pages
    * Find links with CSS
    * Click those links
    * Fill out forms

### Installation
TBD

```bash
# show version
$vendor/bin/behat --version
behat version 3.3.0

# generate features directory
$vendor/bin/behat --init

# display step definitions in all "suites" 
$vendor/bin/behat -dl
$vendor/bin/behat -di

# display step definitions for specific suite
$vendor/bin/behat --suite=default -dl
$vendor/bin/behat --suite=default -di

```
#### Workflow
```bash
# generate features directory and FeaturesContext.php
$var/bin/behat --init

# Create my_feature.feature file and write Scenarios
...

# Show missing feature steps
$vendor/bin/behat features/bootstrap/my_feature.feature

# Automatically missing feature steps
# this will add methods to class FeatureContext in FeatureContext.php
# all features
$vendor/bin/behat --dry-run --append-snippets

# single feature
$ vendor/bin/behat features/bootstrap/my_feature.feature --dry-run --append-snippets

# implement methods in FeatureContext class
...

# implement classes for MyFeature in the application
...

# test all Scenarios in MyFeature
$vendor/bin/behat features/bootstrap/my_feature

# test Scenario starting on line 6 in my_feature.feature
$vendor/bin/behat features/bootstrap/my_feature:6
```
### Context Organization and Suites
* Use multiple contexts and suites to organize tests
  * Contexts provide the step definitions (methods) that you can use
```yaml
# behat.yml
# Example of using multiple contexts and suites
default:
  extensions:
    Behat\MinkExtension:
      base_url: http://localhost:63343
      goutte: ~
      selenium2: ~

  suites:
    default:
      contexts:
        - FeatureContext
        - Behat\MinkExtension\Context\MinkContext
      paths: [%paths.base%/features/web]

    commands:
      contexts:
        - CommandLineProcessContext
      paths: [%paths.base%/features/commands]
```
```bash
# list step definitions for default suite
vendor/bin/behat --suite=default -dl

# run features in default suite
vendor/bin/behat 

# list step definitions for default suite
vendor/bin/behat --suite=default -dl

# run features in 'commands' suite
vendor/bin/behat --suite=commands

```
## Behat for Symfony Sites
* [How To Configure Behat with Symfony 4](https://medium.com/@takeit/how-to-configure-behat-with-symfony-4-2d6ba6c4608)

## Behat for Drupal Sites
***
### Behat Drupal Extension
The [Behat Drupal Extension](https://www.drupal.org/project/drupalextension) is an integration layer between Behat, Mink Extension, and Drupal. 
It provides step definitions for common testing scenarios specific to Drupal sites.

* Components for Drupal site Behat testing
  * Behat
  * Mink 
  * Behat Drupal Extension contrib - Behat/Mink extension that provides Drupal specific "Step definitions"
  * Behat Runner contrib - Makes it easy to discover and run Behat tests _(Use is optional)_

* Behat Drupal Extension adds these _Contexts_ (step definitions)
  * RawDrupalContext
    * Provides no step definitions, but all of the necessary functionality for interacting with Drupal, and with the browser via Mink sessions.
  * DrupalContext
    * Provides step-definitions for creating users, terms, and nodes.
  * MinkContext
    * Builds on top of the Mink Extension and adds steps specific to regions and forms.
  * MarkupContext
    * Contains step definitions that deal with low-level markup (such as tags, classes, and attributes).
  * MessageContext
    * Step-definitions that are specific to Drupal messages that get displayed (notice, warning, and error).
  * DrushContext
    * Allows steps to directly call drush commands.

#### Installation
```bash
# option #1 - install drupal/drupal-extension (preferred)
# this will also install behat/behat, behat/mink etc.
# from Drupal root directory
$composer require drupal/drupal-extension:~3.0

# from Drupal root directory
# option #2 - install behat and related packages manually
$composer require behat/behat
$composer require behat/mink
$composer require behat/mink-selenium2-driver
$composer require behat/mink-extension
$composer require drupal/drupal-extension:~3.0
```
#### Examples
[Black Box Driver - Regions](http://behat-drupal-extension.readthedocs.io/en/3.1/blackbox.html#example)  
[Black Box Driver - Message Selectors](http://behat-drupal-extension.readthedocs.io/en/3.1/blackbox.html#message-selectors)  
[Drush Driver - User Creation](http://behat-drupal-extension.readthedocs.io/en/3.1/drush.html#example)  
[Drupal Driver - Node Creation (and more!)](http://behat-drupal-extension.readthedocs.io/en/3.1/drupalapi.html#enable-the-drupal-api-driver)  

#### Standalone test demo
See links
* [Stand-alone installation](http://behat-drupal-extension.readthedocs.io/en/3.1/localinstall.html)  
* [d8dev.dev](https://bitbucket.org/raynaldmo/d8dev)  (d8dev/drupal_behat_demo)  

#### Resources
[Behat Drupal Extension](https://www.drupal.org/project/drupalextension)  
[Drupal Extension to Behat and Mink](http://behat-drupal-extension.readthedocs.io/en/3.1/index.html)  
[Testing Your Drupal Site with Behat](https://www.phparch.com/2016/08/testing-your-drupal-site-with-behat/)  
[Case study: Behaviour-driven development (BBD) using Behat and Drupal](https://agile.coop/blog/case-study-behaviour-driven-development-bbd-using-behat-and-drupal-forest-desk)  
[Automated BDD Testing In Drupal With Behat ](https://www.youtube.com/watch?v=FMe8SL19nRo)  
[Drupal.org BDD tests](https://www.drupal.org/drupalorg/docs/build/bdd-tests)  
