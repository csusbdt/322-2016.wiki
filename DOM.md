## Overview

The abbreviation DOM stands for "document object model."  The DOM provides a way for Javascript to access HTML content in a Web page in an object-oriented way.  This allows the developer to modify the Web page through Javascript.

## Instructions

Do the 4 [Javascript DOM Tutorials](https://dom-tutorials.appspot.com/). You can skip the final exercises and the end of each tutorial.

Create 4 Web pages, one for each of the 4 tutorials.  Each Web page should illustrate the concepts and techniques covered in the corresponding tutorial.  In other words, each Web page should solve a problem similar to the one stated as exercise at the end of the corresponding tutorial.

## Notes

Tutorial 1 covers the following DOM features.

* document.getElementById()
* __el__.childNodes
* __el__.firstChild and __el__.lastChild
* __el__.nextSibling and __el__.previousSibling
* __el__.parentNode

Tutorial 2 covers the following DOM features.

* __el__.innerHTML (Don't use for security reasons.)
* __parent__.removeChild (Needs to be called on the child's parent.)
* __el__.appendChild (Can also be thought of as "moveChild" because it detaches from any existing parent.)
* document.createTextNode()
* document.createElement()

Tutorial 3 covers the following DOM features.

* __el__.onclick (Set to a callback function in which _this_ refers to the element clicked. Not recommended because of possible conflict with libraries that set their own event listeners.)
* __el__.style
* __el__.addEventListener('click', __listener__, false) (The listener is called with an event object, which has _target_ as a useful attribute.)
* __el__.removeEventListener('click', __listener__, false) 
* Event listeners are called with event objects.
   * __event__.target is the element emitting the event.
   * __event__.preventDefault() supresses normal results of event.


Tutorial 4 covers the following DOM features.

* The XMLHttpRequest constructor.
   * __req__.open('GET', url)
   * __req__.onreadystatechange (Set to a response handler function in which _this_ refers to the XMLHttpRequest object.)
   * __req__.send()
   * __req__.readyState (Set to 4 when response is complete.)
   * __req__.status (Set to 200 to indicate success.)
   * __req__.responseText
   * __req__.responseXML
      * __xml__.getAttribute(__attr_name__)

## Submission




