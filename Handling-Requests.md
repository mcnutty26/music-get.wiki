##Request Routing

So, the front end has sent us a request. Where does it actually go? The back end is bound to port 8080 and uses Jetty, which is a Java HTTP server project by the Eclipse Foundation. The `StartServer` class is used to spool up a new web server. In `StartServer.java` music-get creates and starts a Jetty instance with the following code:

    Server server = new Server(8080);
    server.setHandler(new ProcessServer(process_queue, directory));
    
and then
```java
server.start();
server.join();
```

Jetty is run in a separate thread to the rest of the program to allow it to handle requests without interfering with other functionality (and vice versa). You'll notice that we pass in a new instance of `ProcessServer` when we set the handler for the server - this tells Jetty to route any requests it receives there. In `ProcessServer.java` you can see a number of endpoints defined in the `handle` function for different things users might want to do:

```java
switch(target) {
    case "/list":
        list(out);
        break;
    case "/last":
        last(out);
        break;
```

These are called when a request is received for [your_ip_address]:8080/[target], and all interact with the queue in some way. The back end is 'bound' to port 8080, which means that it is the only thing that can receive requests sent to that port. The `list`, `last`, and `downloading` endpoints all make use of a helper function called `json_array_list` to transform an element of the queue (which is an ArrayList) into JSON so it can be returned to the user. There's also the mysterious `MultipartConfigElement`. Don't worry about that, it just allows us to handle `multipart/form-data` submissions from forms, which is required for file uploads. Finally, the `redirect` function is used to send the requester back to the front end. This is done after they query an endpoint for which they will need redirecting. This happens if they make the request directly as opposed to via AJAX.

##Endpoints
###List, Last, Downloading, and Current
The `list`, `last`, and `downloading` endpoints are fairly trivial, and each access a different ArrayList from the queue and return it as JSON (described above). If an item has an alias associated with it, that alias is injected into the returned JSON. The `current` endpoint returns the name of a single item from the ``played`` ArrayList.

###Add
The `add` endpoint is more interesting though. First we create a unique GUID to identify the file when we store it on disk:

```java
String guid = UUID.randomUUID().toString();
```

Then we save the file part of the POST data to disk:

```java
uploaded_file = request.getPart("file");;
uploaded_file.write(directory + guid);
```

Where `directory` is the directory for submitted files to be stored in (set in `MusicGet.java`). Then a new queue item is created to represent the uploaded file:

```java
QueueItem new_item = new QueueItem(guid, extractFileName(uploaded_file), request.getRemoteAddr());
process_queue.new_item(new_item);
```

There is a small amount of additional processing to make sure that the user didn't submit an empty file. We also make use of the `extractFileName` function which get the name of the file the user submitted from the POST data.

###Url
The `url` endpoint spawns a new instance of the `YoutubeDownload` class and sets it running in a separate thread to download the video at the supplied URL. In `YoutubeDownload.java` you can see how we add a temporary item to the `bucket_youtube` ArrayList in the queue, so we can keep the user informed about which videos of theirs are still processing. We then call `youtube-dl` twice - once to get the name of the video:

```java
ProcessBuilder pb = new ProcessBuilder(
    Paths.get("").toAbsolutePath().toString() + "/youtube-dl", "--get-filename"
    , "-o%(title)s", "--restrict-filenames", "--no-playlist", URL);
```

 and once to download it to disk. Note how on the second invocation the `--get-filename` flag is omitted and the output file name changes from the video name and extension to the GUID we generated. This then gets stored in the queue proper and the temporary item is removed.

###Remove
This endpoint removes an item with the provided GUID, provided that the user requesting the removal is at the same IP address as the user who queued the item (i.e. that they are the same person).

###Alias and Add Alias
Alias searches the alias map for the provided IP address and returns a string indicating if there is an entry under that address. Add Aliad checks if the user has an alias (as above) and creates a new entry in the alias map for that user with the provided alias if not.

###Kill
Reads the password in from `config.ini` and if it matches the supplied password runs `killall mplayer` to stop whatever is currently playing.

###Admin Remove
Does the same thing as `remove`, but loads and checks the password first.

##Moving On
Check out the [[Queue|The-Queue]] for more information on how items are stored within music-get.