## Background

Read about [the JSON data representation format](http://json.org/).

## Video

In the following 4 videos, I walk through the examples given below, which explain Ajax and a little bit of PHP.  I do not solve the GitHub Markdown API problem stated in the instructions but I do present a foundation to solve it.  You may optionally watch these videos if you want to hear what I have to say.

* [Video 1](https://youtu.be/_YiBH2knJpE)
* [Video 2](https://youtu.be/cKmV4i5kQVg)
* [Video 3](https://youtu.be/_5uly1YlW-Y)
* [Video 4](https://youtu.be/4pTLHCDWVbo)

Create some data in the JSON format.  Place the following in a file named _ajax-data.json_.

~~~
{
    "msg": "Hello."
}
~~~

Create a file named _ajax.js_ with the following implementation of a function named _ajax_.

~~~
// ajax.js
//
// The following ajax function assumes that all data sent and received is in
// the form of a json encoded object sent using an http POST.
function ajax(url, reqObj, handler) {
    var req = new XMLHttpRequest();
    if (!req) {
        alert('Browser not supported.');
        return;
    }
    req.onreadystatechange = function() {
        var resp;
        if (this.readyState === XMLHttpRequest.DONE) {
            if (this.status === 200) {
                if (this.responseText.trim().length === 0) {
                    handler({});
                    return;
                }
                try {
                    resp = JSON.parse(this.responseText);
                } catch(e) {
                    handler({ 
                        result: 'error', 
                        msg: 'JSON.parse exception.\n' + this.responseText
                    });
                }
                handler(resp);
            } else {
                handler({ result: 'error', msg: 'There was a problem with the request.'});
            }
        }
    };
    req.open('POST', url);
    req.setRequestHeader("Content-type", "application/json");
    req.send(JSON.stringify(reqObj));
}
~~~

With the ajax function defined above, you can do something like the following to retrieve JSON data and insert it into the Web page.  Create a file named _index.html_ with the following contents.

~~~
<div id="container" />

<script src="ajax.js"></script>

<script>
/* global ajax */
var container = document.getElementById('container');
ajax('ajax-data.json', null, function(resp) {
    container.appendChild(document.createTextNode(resp.msg));
});
</script>
~~~

Start the Apache Web server and test that the Web page displays "Hello."

The next step is to create a PHP script that processes data sent to it.

Create msg.php with the following contents.

~~~
<?php 
$request = json_decode(file_get_contents("php://input"), true);
$array = [
    "msg" => "Hello, " . $request.name . "."
];
echo json_encode($array); 
?>
~~~

If you send `{ "name": "Bob" }` to msg.php, it will return `{ "msg": "Hello, Bob." }`

Create a file msg.html that contains a text box and a submit button.  When the user types their name into the textbox and then clicks the submit button, the page sends the name (as illustrated above) to msg.php.  When it receives a response, it displays the return message in the Web page.

## Instructions

In your _cse322_ workspace, create a folder named _ajax_.  Place all the work you do for this assignment in this folder.

Use the [GitHub Markdown API](https://developer.github.com/v3/markdown/) to convert Markdown to HTML in a Web page.  The Web page should have a textarea element for the user to enter multiple lines of Markdown text.  There should also be a transform button.  When the user clicks the transform button, Javascript submits the text to the raw mode GitHub markdown API and renders the result in the Web page.  To do this, you need to make requests to the following url.

~~~
https://api.github.com/markdown.
~~~

Do not display the result in a popup window; insert the returned HTML into the document so that it is rendered to the user in the normal way.

Solve this problem by using the XMLHttpRequest object that you learned about in the previous assignment.  Do not use Ajax facilities of a library such as jQuery. Do not use jQuery or other library to insert the result into the document.

## Submission

Send an email to the course TA with a link to your workspace.  Write _ajax assignment_ in the subject line of the email.
