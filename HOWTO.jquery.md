# JQuery
* jQuery is a JavaScript based _DOM manipulation library_
* To collect a group of DOM elements, pass a selector to the ```jQuery()``` function
* ```jQuery()``` function returns a jQuery object (that's array like)
```
let obj = jQuery('selector');  // obj is a jQuery object
let obj = $('selector');       // $ is an alias for jQuery
```
# jQuery Features
*  Access elements in a document
```
let p = $('div.content').find('p');
```
* Modify appearance of web page
```
$('ul > li:first').addClass('active');
```
* Alter contents of a web page
```
$('#container').append('<a href="more.html">More</a>');
```
* Respond to user input
```
$('button.show-details').click(function() {
  $('div.details').show();
});
```
* Animate changes
```
$('div.details').slideDown();
```
* AJAX support
```
$('div.details').load('more.html');
```
* Utility functions
```
let total = 0;
$.each(obj, function(key, value) {
  total += value;
});
```
* DOM ready
```
$(document).ready(function() {
  // Code runs when DOM is ready
   ...
});

OR
$(function() {
  // ..
});

$(window).load(function() {
  // Code runs when entire page (images etc.) is loaded and not
  // just when DOM is ready
        ...
});

// Pure JavaScript version
window.onload = function() {
  // Code runs when entire page is loaded;
};
```

# jQuery Object
* Select _**all**_ ```<h1>``` elements
```
let $h1 = $('h1');          // $h1 is a jQuery object

let $first_h1 = $h1.eq(0)    // select first <h1> (as jQuery object)
let first_h1 = $h1.get(0);   // Select first <h1> DOM element
let first_h1 = $h1[0];       // Select first <h1> DOM element
```
* Equality of jQuery objects
```
var $logo1 = $('#logo');
var $logo2 = $('#logo');
$logo1 === $logo2;                 // false
$logo1.get(0) === $logo2.get(0);   // true, same DOM element
```

## jQuery Operations
## Attribute Manipulation
* Use ```attr``` method of jQuery object
``` $('selector').attr('attribute', 'string')```
```
// Example 1 - set attribute
$('a.main').attr('href','http://example.com');

// Example 2 - get attribute
var href = $('a').attr('href');  // return href attribute of first <a>
```

## Selecting Elements
* The most basic use of jQuery is to select element(s) and do something (manipulate) them
* Select by ID
```
let myId = $('#myId');
```
* Select by Tag
```
let div = $('div');
```
* Select by class name
```
let myClass = $('.myClass');
let myClass = $('.myClass.myClass1'); // <div class='myClass myClass1'></div>
```
* Select by attribute
```
let input = $('input[name="first_name"]');
let input1 = $('input[type="email"][placeholder]'); // has placeholder attribute
```
* Select by descendant CSS selector (use space between selectors)
```
let li = $('#contents ul.people li')
...
<div id="contents">
  <ul class="people>
    <li>...</li>  // above selects all li elements
    <li>...</li>
    <li>...</li>
  </ul>
</div>
```
* Select by pseudo-selector
```
let a = $('a.external:first');
let input = $('#myForm:input');
let div = $('div:gt(2)');
```
* Select all elements
```
$('*').css('border', '2px solid #000')
```
* Select by multiple selectors - logical OR (use comma between selectors)
```
$('#container, #note').css('color', 'orangered');
$('p, hi.red, #title').css({color : '#777'});
```
* Select by hierarchy
```
1. Child                  >         $('#title > .red')
2. Descendant             'space'   $(.wrapper .red')
3. General sibling        +         $('h1 + p')    // immediate sibling only
4. Adjacent sibling       ~         $('.bold ~ p') // all siblings
```
* Select by position (using filters)
TBD
* Select form elements using filters
```
:button, :checkbox, :checked, :disabled, :enabled, :radio
:input, :password, :reset, :file, :selected, :submit, :image

// Examples
let button = $('input:button');
let input = $(':input');
let radio = $('input:radio');
let checked = $('input:checked');
```
* Select using child filters (Similar to CSS pseudo-class selectors)
```
:first-child, :last-child, :nth-child(), :nth-last-child(), :only-child
:first-of-type, :last-of-type, :nth-last-of-type(), :nth-of-type(), :only-of-type

// Examples
var $h2 = $('div > h2:first-of-type');
var $li = $('li:nth-child(3n+1)');
```
* Select using other filters
```
:contains, :empty, :focus, :has(), :not(), :parent, :visible, :hidden

// Examples
TBD
```

## Choosing Selectors
- When using selectors, to boost their performances keep in mind the
following points:

1. Don't use the universal selector (*) (explicitly or implicitly)

2. The best selectors are the id, class and element selectors,
because under the hood jQuery uses native JavaScript functions.

3. The best performance is achieved using the id selector.

4. Never prepend a tag name before an id, it'll slow down the
selector.

// Example
don't turn $('#content') into $('div#content').

5. If your selection needs more than one selector, start with the
id selector if possible

// Example
$('#content p.border').

6. Remember to use the context parameter or the find() method when
possible

// Example
turn $('#content p.border') into $('p.border','#content')

or equivalently into $('#content').find('p.border').

7. jQuery's selectors engine, called Sizzle, parses selectors from right to left.
Therefore, to speed up your selection, be more specific on the right part and
less on the left.

// Example
turn $('div.wrapper .border') into $('.wrapper p.border').

8. Don't be too specific if the same set of elements can be selected with less
selectors.

// Example
$('#content p.border') is better than $('#content div.wrapper div p.border').

9. If you need to use a filter, it's always better to narrow down the set
of elements and then use the filter.

// Example
turn $(':enabled') into $('#formId').find(':enabled')

or even better

$('#formId').find('input:enabled')

10. Filters such as, :button, :checkbox, :visible, :input, and others are a
jQuery extension and not part of the CSS specification, so they can't take
advantage of the performance provided by querySelectorAll()

To have better performance, it's better to first select elements
using a pure CSS selector and then filter using filter()

// Example
.filter(':input')

11. Filters such as, :image, :text, :password, :reset and others are a jQuery
extension and not part of the CSS specification, so they can't take advantage
of the performance provided by querySelectorAll().

To have better performance, it's better to select using the attribute selector.

// Example
 turn $(':reset') into $('[type=reset]').

12. To improve the performance of the Not Equal attribute selector in browsers
that support querySelectorAll(), use the not() method.

 // Example
 turn $('.border [placeholder!=Age]') into
 $('.border').not('[placeholder=Age]').

13. To improve the performance of :lt() filter in modern browsers, use
the slice() method.

//Example
turn $('.border: lt(2)') into $('.border').slice(0, 3).

14. To improve the performance of the :gt() filter in modern browsers,
use the slice() method

// Example
turn $('.border:gt(2)') into $('.border').slice(3).

15. To improve the performance of the :has() filter in modern browsers,
use the has() method.

// Example
turn $('div:has(p.border)') into $('div').has('p.border').
DOM Traversal Methods
- Once a selection is made, use the following methods to traverse deeper into
what was selected.

- find(), next(), nextAll(), nextUntil(), prev(), closest()
- children(), parent(), parents(), siblings()

// Examples
TBD
Collection Filter Methods
- Use these methods on jQuery collections/elements
- filter(), first(), last(), eq(), has(), map(), slice()

// Examples
TBD
Selection Context
- Second (optional) argument to $() function

// Example
var $li = $('li', '#content');      // more efficient than $('#content li')
var $li = $('#content').find('li'); // better yet
Getters & Setters
- jQuery 'overloads' it's methods
- Setters affect all elements in a selection
- Getters get the requested value for only the first element

// Example
var html = $('h1').html();           // Getter returns html content of first h1
var obj = $('h1').html('H1 Heading); // Setter, affects all h1 elements
Method Chaining
// Example
$('#content)
.find('h3')
.eq(2)
.html('new text for for third h3')
.end()         // restore the selection to all h3 elements
.eq(0)
.html('new text for first h3');
Inserting Elements
- Use these methods on jQuery collections/elements
- after(), insertAfter(), before(), insertBefore()
- append(), appendTo()
- prepend(), prependTo()

// Example - insert content after or before selected element(s)
$('.inner').after('<p>Test</p>');

var $p = $('<p>This is line 1</p>');
$('.inner').after($p);

$('<p>Test</p>').insertAfter('.inner');
$($p).insertAfter('.inner');

$('.inner').before($p);
$($p).insertBefore('.inner');

// Example - append content to selected element(s)
$('.inner').append('<p>This is a line</p>');

$($p).appendTo('.inner');

- prepend() is analogous to append()
- prependTo() is analogous to appendTo()
Removing Elements
- Use these methods on jQuery collections/elements
remove()    // associated data and events are removed
detach()    // data and events persist
empty()     // remove contents (html)
Creating Elements
// Examples
var $li = $("<li>class=\"new\">New List Item</li>")

var $a = $("a", { html : "A link", class : "new", href : "www.example.com");
Cloning Elements
- Use clone() method on jQuery collection/elements

// Example
var $copyDiv = $('div');
CSS
- Use css() method on jQuery collection/elements to get/set css inline style

// Examples
$('h1').css('color', 'orangered');
$('h1').css({fontSize : '2em', backgroundColor : 'yellow'});

- Use of css() method is discouraged - use classes instead

// Examples
.highlite {
  background-color : yellow;
}

var $h1 = $('h1');            // select all h1 elements
$h1.addClass('highlite');
$h1.removeClass('highlite');
$h1.toggleClass('highlite');

var hasClass = $h1.hasClass('highlite');

- Dimension related methods

$('selector').width();
$('selector').height();
$('selector').position();
Events
Event Handling
- Handling events

1. Simple event handling

<button class="send">Send</button>
.....

$('button.send').on('click', function(evt) {
    //
});

2. Multiple events, single handler

$('div').on('mouseenter mouseleave', function(evt) {
    //
});

3. Multiple events and handlers

$('div').on( {
    mouseenter : function(evt) {
        //
    };
    mouseleave : function(evt) {
        //
    };
    click : function(evt) {
        //
    }
});

- Passing data to event handler

$('button').on('click', {pos : 100}, function(evt) {
    //
});

- Run handler only once

$('button.send').one('click', function(evt) {
  //
});

- Disconnect handler

$('button.send').off('click');

- Trigger event
$('button.send').trigger('click');
Event Delegation
- Event delegation allows us to attach a single event listener/handler to a
parent element that fires for all descendants matching a selector

// Example
<ul id="list">
  <li><a href="...">Link 1</a></li>
  <li><a href="...">Link 2</a></li>
  <li><a href="...">Link 3</a></li>
  ...
</ul>

$("#list").on("click", "a", function(evt) {
    var $elem = $(this);
    if ($elem.is("a") {
        //
    }
});