Read about [the JSON data representation format](http://json.org/).

Tutorial 4 covers the following DOM features.

* __req__ = new XMLHttpRequest()
* __req__.open('GET', url)
* __req__.onreadystatechange (Set to a response handler function in which _this_ refers to the XMLHttpRequest object.)
* __req__.send()
* __req__.readyState (Set to 4 when response is complete.)
* __req__.status (Set to 200 to indicate success.)
* __req__.responseText
* __req__.responseXML
   * __xml__.getAttribute(__attr_name__)
* JSON.parse()


For the AJAX request, use the browser's _XMLHttpRequest_ constructor to communicate with the PHP running on the server side.  Do not use a library such as jQuery to do the AJAX request.  Use the browser's _JSON.parse_ function to parse the response into a Javascript object.  The following code accomplishes this and can be used through out the remainder of the course for all ajax requests.

~~~
// The following ajax function assumes that all data sent and received is in
// the form of a json encoded object sent using an http POST.
function ajax(url, requestObject, responseHandler) {
    var httpRequest = new XMLHttpRequest();
    if (!httpRequest) {
        alert('Browser not supported.');
        return;
    }
    httpRequest.onreadystatechange = function() {
        var responseObject;
        if (httpRequest.readyState === XMLHttpRequest.DONE) {
            if (httpRequest.status === 200) {
                if (httpRequest.responseText.trim().length === 0) {
                    responseHandler({});
                    return;
                }
                try {
                    responseObject = JSON.parse(httpRequest.responseText);
                } catch(e) {
                    responseHandler({ 
                        result: 'error', 
                        msg: 'JSON.parse exception.\n' + httpRequest.responseText
                    });
                }
                responseHandler(responseObject);
            } else {
                responseHandler({ result: 'error', msg: 'There was a problem with the request.'});
            }
        }
    };
    httpRequest.open('POST', url);
    httpRequest.setRequestHeader("Content-type", "application/json");
    httpRequest.send(JSON.stringify(requestObject));
}
~~~

You can place this code into a file named _ajax.js_ and include it in your html file with the following.

~~~
<script src="ajax.js"></script>
~~~

With the ajax function defined above, you can do something like the following to retrieve the page counter and insert it into the Web page.  You will frequently hear people say "insert it into the DOM".

~~~
<p>
Page Views: <span id="page_views"></span>
</p>

<script>
ajax('page_views.php', null, function(responseObject) {
	document.getElementById('page_views').innerHTML = responseObject.counter;
});
</script>
~~~ 
