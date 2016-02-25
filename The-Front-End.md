The front end of music-get is the part that users interact with, and provides a nice way of sending requests to the 'back end' (which actually does all of the heavy lifting). It is separate from the back end, so you could write a different front end if the fancy took you. All of the front end uses the [Flat UI](http://designmodo.github.io/Flat-UI/) bootstrap theme.

##index.php
This page allows users to queue files from their computers:

```html
<form action="http://<?=$server_ip?>:8080/add" method="post" enctype="multipart/form-data">
```

as well as YouTube videos:

```html
<form action="http://<?=$server_ip?>:8080/url" method="post" enctype="multipart/form-data">
```

Notice how these forms send the user to different URLs on port 8080? The main part of music-get, the back end is listening on that port. Each type of request a user could make has its own endpoint like `/add` or `/url`. The full list of endpoints is available in the project readme file.

The next thing happening in `index.php` is the listing of any videos that the user queued which are currently downloading. These are filtered by IP address, so users only see the items which they queued themselves:

```php
    $json = file_get_contents("http://localhost:8080/downloading");
    $data = json_decode($json, true);
    foreach ($data as $item) {
        if ($client_ip == $item['ip']) {
            echo "Downloading " . $item['name'] . "<br>";
        }
    }
```

We use `localhost` here because the page is making the request server side, as opposed to above where the user is making the request. 

The listing of queued and currently playing items is handled by a playing.php, and the index page just makes AJAX requests to keep the information up to date. When the page loads we define a callback function which gets called every 1000 miliseconds. This function gets the data we need and sets the HTML of the currently playing and queued elements accordingly.

```html
<body onload="init()">
```

```javascript
    function init(){
            window.setInterval(function(){
    	        $.ajax({url: 'http://<?=$server_name?>:8080/current',
		    method: 'POST'})
	        .done(function(data){
		    document.getElementById("current").innerHTML = data;
	        });
	        $.ajax({url: 'http://<?=$server_name?>/playing.php',
		    method: 'POST'})
	        .done(function(data){
		    document.getElementById("playing").innerHTML = data;
	        });
	    }, 1000);
	}
```

Next we query the server to find out if the user has set themselves an alias:
```php
<?php if (file_get_contents("http://localhost:8080/alias?ip=" . rawurlencode($client_ip)) == "canalias") {?>
```

If they haven't, then we show them a form which allows them to set an alias.

Finally, the javascript `remove` function gets called whenever a user attempts to remove one of their own items from the queue, and sends a request to the back end with the GUID of the chosen video. It will only be removed from the queue if this user was the one to queue it in the first place (determined by IP address).

```javascript
function remove_item(arg) {
    $.ajax({url: 'http://<?=$server_ip?>:8080/remove',
        method: 'POST',
        data: {'guid': arg}})
        location.replace('http://<?=$server_ip?>');
    }
```

##playing.php
This file loads in the items currently queued and displays them in the order they will be played (see the [[queue|The-Queue]] for more info). It is a bit intimidating, but we'll break it down into high level chunks to make this less painful:

* Load in the list of items currently queued
* Add an item to the current bucket _if_ there is not currently an item with the same IP address in the bucket
* When we cannot add any more items to the current bucket, print it out (if the item has an alias associated with it, print that instead of the IP address)
* Leave a space after the bucket so users can tell them apart
* Repeat this process until there are no more items left to print

This process is slightly different on the first run through because we also need to take into account which users have already had something played in the current bucket. This is done by querying the `/last` endpoint. Additionally, we display a cross icon next to items which the requesting user queued up (again, filtered by IP address):

```php
  echo "<td>" . ($client_ip == $item[1] ? "<a class=\"fui-cross ajax-button\" onclick=\"remove_item('$guid')\"></a>" : "") . "</td>";
```

##admin.php
Unfortunately, sometimes people are jerks. If a video gets played that really shouldn't be, this page allows an admin to stop the currently playing item:

```html
<input type="submit" class="btn btn-danger btn-lg btn-block" onclick="remove_current()" value="Kill current item">
```

```javascript
function remove_current() {
    $.ajax({url: 'http://<?=$server_ip?>:8080/admin/kill',
        method: 'POST',
        data: {'pw' : '<?=$pw?>'}})
        location.replace('http://<?=$server_ip?>/admin.php');
    }
```

Where `$pw` is the password used to log in to the admin page. It should be the only text in `/bin/config.ini`, and gets read in at the start of the page. However, prevention is better than cure, so admins can also remove items in the queue before they are played. The code used to display the queue is the same as on `index.php`, but queries the `/admin/remove` endpoint instead (this also takes a password). The cross icon is displayed next to every video in the queue, instead of the reduced selection that regular users get.

##about.html
This page just contains some information about music-get (like a link to the source code).

##Moving On
Check out [[Handling Requests|Handling-Requests]] for more information on how music-get deals with requests sent from the front end.