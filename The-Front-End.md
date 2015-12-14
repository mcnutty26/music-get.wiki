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

Notice how these forms send the user to different URLs on port 8080? The main part of music-get, the back end is listening on that port. Each type of request a user could make has its own endpoint like `/add` or `/url`.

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

We use `localhost` here because the page is making the request, as opposed to above where the user is making the request. The next code block loads in the items currently queued and displays them in the order they will be played (see the [[queue|The-Queue]] for more info). It is a bit intimidating, but we'll break it down into high level chunks to make this less painful:

* Load in the list of items currently queued
* Add an item to the current bucket _if_ there is not currently an item with the same IP address in the bucket
* When we cannot add any more items to the current bucket, print it out
* Leave a space after the bucket so users can tell them apart
* Repeat this process until there are no more items left to print

This process is slightly different on the first run through because we also need to take into account which users have already had something played in the current bucket. This is done by querying the `/last` endpoint. Additionally, we display a cross icon next to items which the requesting user queued up (again, filtered by IP address):

```php
  echo "<td>" . ($client_ip == $item[1] ? "<a class=\"fui-cross ajax-button\" onclick=\"remove_item('$guid')\"></a>" : "") . "</td>";
```

The js `remove` function which gets called sends a request to the back end with the GUID of the chosen video. It will only be removed from the queue if this user was the one to queue it in the first place.

```javascript
function remove_item(arg) {
    $.ajax({url: 'http://<?=$server_ip?>:8080/remove',
        method: 'POST',
        data: {'guid': arg}})
        location.replace('http://<?=$server_ip?>');
    }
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