## YAML - YAML Ain't Markup Language
* YAML is a _**file format for describing data**_
* It's intended to take complex data structures and represent them in a human readable way
* Easy for programming languages to parse into their native data structures
  * Ex: _PHP YAML parser converts YAML to arrays_
* YAML files are typically used for configuration

### Why YAML ?
* Easy to read, no opening/closing tags
* Supported by most programming languages
* Superset of JSON, so you can use JSON-like syntax
* Smart about scalar types
* You can leave comments in your YAML files.
* Symfony uses it

#### Example YAML value (key/value pair)

In the example below :  
```yaml
name: Raynald Mompoint  
```

key is name, &nbsp;: is the separator,  &nbsp;value is Raynald Mompoint  

#### In YAML files

- Newlines are important and have syntactical meaning
- One key/value pair per line
- Colon is use as a separator in key, value pair
- Use indentation for compound data types
- Use spaces, not tabs for indentation

#### Example YAML file (test.yml)
```yaml
uuid: ''  
name: raynaldmo  
mail: 'admin@example.com'  
slogan: 'What u gonna do today ?'  
page:  
  403: ''  
  404: ''  
  front: user/login  
admin_compact_mode: false  
weigh_select_max: 100  
langcode: en  
```
- page is a compound data type

#### Scalar Data Types
```yaml
key_s: hello world    # string  
key_i: 43             # int  
key_f: 3.14159        # float  
key_b: true           # boolean  
key_n: null           # null  
key_ts: 2014-04-03    # unix timestamp  
```

#### Compound Data Types
```yaml
key_ia:                # list (PHP indexed array)  
  - raynald  
  - raynaldmo  
  - 55  
key_aa:                 # PHP associative array  
  name: raynald  
  user: raynaldmo  
  status: active  
```
#### More YAML examples
```yaml
# Start comments with a hash sign.
array_without_keys:
  - one
  - two
  - three

inline_array_without_keys: [one, two, three]

# Multi-dimensional array
users:
  - name: test
    email: test@example.com
  - name: test1
    email: test1@example.com

KeysCanBeCamelCase: SoCanValues

Spaces are fine in keys    : Values can have spaces, too

"  Spaces at the beginning or end need quotes  ": 'You can use single or double quotes'

"Use double quotes for \n new lines": 'Use two single quotes '' for a quote in a single quote'

Types:
  Boolean: true
  Integer: 10
  "Null": null # Hey, a comment! Need quotes for the word 'Null'
  Float: 1.3
  Hexidecimal: 0xC
  Date: 2020-06-06
  Full date uses ISO-8601 standard: 2001-12-14t21:59:43.10-05:00

Arrays can have keys and use any number of spaces (but not tabs):
  One:     1
  Two:     2
  Three:   3

Inline array with keys: {one: 1, two: 2, three: 3}

And oh my we can nest:
  Heron:
    - Tall
    - Beautiful
    - Loud (just come up behind one to find out)
  Swallow:
    European:
      - Brown
      - Quick
    Asian: [Brown,Quick]

We can do inline nesting as well:
  - [An array, [with, an, array, inside]]
  - [Another array, [with, an, array, inside]]

White space preserver: |
  The pipe is like a heredoc, where
    you can output    anything you'd like! Go white space!
  But you do have to indent.

Multi-lined text: >
  And the angled bracket
  lets you bring a multi-lined string
  into one line.
```

### YAML in Drupal

- Lists of things that don't require code execution
    * replaces hook_hook_info()
- Meta-data about projects e.g  - mymodule.info.yml
    * replaces mymodule.info and
- Storage for configuration data
- Routing, service declarations, permissions
- YAML files are parsed by Drupal\Component\Serialization\YAML

- Downloaded yaml_sandbox project. It's located at modules/contrib/yaml_sandbox

### Resources
[The YAML Format](http://symfony.com/doc/current/components/yaml/yaml_format.html)  
[Serialize and Unserialize online tool](https://www.unserialize.me/)  