## Instructions

Read about [the JSON data representation format](http://json.org/).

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

NEXT STEP: create a PHP script that processes data sent to it.

Create msg.php with the following contents.

~~~
<?php 
$array = [
    "msg" => "Hello, " . $_POST['name'] . "."
];
echo json_encode($array); 
?>
~~~

If you send `{ "name": "Bob" }` to msg.php, it will return `{ "msg": "Hello, Bob." }`

Create a file msg.html that contains a text box and a submit button.  When the user types their name into the textbox and then clicks the submit button, the page sends the name (as illustrated above) to msg.php.  When it receives a response, it displays the return message in the Web page.

## Submission
