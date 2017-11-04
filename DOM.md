## Overview

The abbreviation DOM stands for _document object model._  The DOM provides a way for Javascript to access HTML content in a Web page in an object-oriented way.  This allows the Web application developer to control their Web pages through Javascript on the client side.

Many developers use jQuery to interact with the DOM.  However, there are [simple alternatives to jQuery](http://youmightnotneedjquery.com/) in many cases.  Regardless of whether you use jQuery or other similar library in the future, interacting directly with the DOM will help you understand what these libraries do and how they work.  In this assignment, you will learn how to interact with a Web page directly with Javascript.

The MDN maintains comprehensive documentation on client-side Web development, including documentation on the [Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model).

## Instructions

Do the first 3 tutorials from [Javascript DOM Tutorials](https://dom-tutorials.appspot.com/). You can skip Tutorial 4 and the final exercises at the end of tutorials 1 through 3.

Create 3 Web pages, one for each of the 3 tutorials.  Each Web page should illustrate the concepts and techniques covered in the corresponding tutorial.  In other words, each Web page should solve a problem similar to the one stated as an exercise at the end of the corresponding tutorial.

## Notes

Tutorial 1 covers the following features for accessing HTML elements.

* document.getElementById()
* __el__.childNodes
* __el__.firstChild and __el__.lastChild
* __el__.nextSibling and __el__.previousSibling
* __el__.parentNode

Tutorial 2 covers the following features for modifying HTML elements.

* __el__.innerHTML (Don't use for security reasons.)
* __parent__.removeChild (Needs to be called on the child's parent.)
* __el__.appendChild (Can also be thought of as "moveChild" because it detaches from any existing parent.)
* document.createTextNode()
* document.createElement()

Tutorial 3 covers the following features for handling user input events.

* __el__.onclick (Set to a callback function in which _this_ refers to the element clicked. Not recommended because of possible conflict with libraries that set their own event listeners.)
* __el__.style
* __el__.addEventListener('click', __listener__, false) (The listener is called with an event object, which has _target_ as a useful attribute.)
* __el__.removeEventListener('click', __listener__, false) 
* Event listeners are called with event objects.
   * __event__.target is the element emitting the event.
   * __event__.preventDefault() supresses normal results of event.

## Submission

Send the instructor an email with a link to your workspace. Include your name in the email and the text _DOM Assignment_ in the subject line your email.



