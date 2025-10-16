# Resources
* [Shopify Partners](https://partners.shopify.com/)
* [Shopify Academy](https://academy.shopify.com)
* [Shopify Developer Documentation](https://shopify.dev)
* [Shopify CLI](https://shopify.dev/docs/api/shopify-cli)
* [Setting Up A Local Environment For Shopify Theme Development](https://dev.to/quratulaiinn/setting-up-a-local-environment-for-shopify-theme-development-2ema)
* [Video | How to use JSON Templates with Shopify Themes](https://youtu.be/bbd8zLhtONA?si=qps8C9NKNRyFUrAp)
* [Video | How to use the Shopify CLI for Building Themes ](https://youtu.be/0EUSvAqxFEA?si=Nq3y9sz7fr_Zh6Xh)

## Code Resources
* [Code That Converts](https://www.codethatconverts.com/)
## Liquid
### Test for empty
* [How to test for empty variables in Liquid](https://www.ditig.com/how-to-test-for-empty-variables-in-liquid#:~:text=The%20blank%20operator%20checks%20whether%20a%20variable,useful%20for%20handling%20strings%2C%20arrays%2C%20and%20objects.)  
* In Shopify Liquid, a variable is considered "empty" in several scenarios, and the way to check for 
this emptiness depends on the specific context and the expected type of value.
* Using ```blank```:
  * The most comprehensive way to check for emptiness for various data types 
    (strings, arrays, objects) is using the blank keyword. A variable is considered _blank_ if it is:
  * nil (undefined or not assigned a value)
  * An empty string ("")
  * An empty array ([])
  * An empty object (e.g., if a product has no image, ```product.image``` might be an empty object) 
```
{% if my_variable == blank %}
  <!-- my_variable is empty or undefined -->
{% else %}
  <!-- my_variable has a value -->
{% endif %}
```
* Checking for ```nil```:
  * If you specifically want to check if a variable is undefined or has no value assigned, you can check for _nil_.
```
{% if my_variable == nil %}
  <!-- my_variable is nil -->
{% endif %}
```
* Checking for ```empty```:
  * The ```empty``` keyword can be used to check if an object exists but contains no data
    This is particularly useful for objects like ```page``` or ```product``` that might be defined but lack content
```
{% if page == empty %}
  <!-- The page object is empty -->
{% endif %}

{% if var == empty %}    
  var is empty
{% else  %}
  var is not empty  // suprisingly 'var is not empty' is printed even though var is not defined
{% endif %}

{% assign var = "" | split: "," %} // create empty array
{% if var == empty %}
  var is empty     // prints 'var is empty'
{% else  %}
  var is not empty
{% endif %}
```
* Combining conditions for robustness:
  For the most robust check, especially when dealing with potentially varied inputs, you can combine these conditions.
```
{% if my_variable and my_variable != nil and my_variable != "" and my_variable != blank %}
  <!-- my_variable has a valid, non-empty value -->
{% else %}
  <!-- my_variable is empty, nil, or undefined -->
{% endif %}
```
* Exa
* In summary:
  * Use blank for a general check across various data types
  * Use nil to specifically check for undefined or unassigned variables
  * Use empty for checking if an object exists but contains no data
  * Combine conditions for the most comprehensive validation
### Unless keyword
* ```{% unless %}```
  * Opposite of ```{% if %}```
  * Is the expression _**false**_, if so code block will be executed

## Theme Development
* Learn Shopify Liquid
  * Start with [Shopify Liquid](https://shopify.github.io/liquid/)
  * Then use [Liquid Reference](https://shopify.dev/docs/api/liquid) and [Shopify Liquid Cheat Sheet](https://www.shopify.com/partners/shopify-cheat-sheet)
* [Build a New Theme](https://shopify.dev/docs/storefronts/themes/getting-started/create)
  * Create Development store (use partners account)
    * Note: 10-9-25 - Workflow for creating development store has changed. Development stores are now
      created in Dev Dashboard. By default, Horizon theme is installed.
    * Use [Simple Sample Data](https://apps.shopify.com/simple-sample-data?st_source=autocomplete&surface_detail=autocomplete_apps) to generate sample products and collections
  * run ```shopify theme init``` - Installs [Shopify Skeleton theme](https://github.com/Shopify/skeleton-theme) 
    * TODO: Try [Taillour](https://taillourtheme.com/)
  * Create ```shopify.theme.toml``` file - sets environment variables for target store and other information
  * Run ```shopify theme dev``` - Sets up local development site (http://127.0.0.1:9292)
    * Need to specify target store (usually development store)
  * ```shopify theme info``` - Displays information about theme environment
  * Run ```shopify theme push --unpublished``` - Uploads theme to target store / site as an unpublished theme
  * Make local changes to theme
  * Run ```shopify theme push``` to upload changes to target store
  * Go to store admin - Check that theme was uploaded
 
* [Customize a Theme](https://shopify.dev/docs/storefronts/themes/getting-started/customize) 
