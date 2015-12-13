The queue in music-get is an instance of the `ProcessQueue` class which is used to keep track of the internal state of the music server. Anything that gets queued up, played, or downloaded is stored in the queue at some point. The queue has three major components which will be covered here, and is composed of ArrayLists of `QueueItem` elements.

##The QueueItem
The `QueueItem` class is used to keep track of items in various parts of the music server. In `QueueItem.java` we can see the three fields that every `QueueItem` has:

```java
public String disk_name;
public String real_name;
public String ip;
```

The `real_name` field is the name of the file as the user provided it (or the name given by `youtube-dl` if it is a YouTube video). The `disk_name` field holds the GUID used as a file name for the item on disk. The `ip` field stores the IP address of the user who queued the item so that buckets can be calculated and users can dequeue their own items. These are set when the item is created, unless an empty item is created in which case the above fields will all be set to null. This is only relevant when `ProcessQueue` is asked to return the next item in the queue but the queue is empty. `QueueItem` overrides the default `equals` function, and so can be safely compared with `.equals()`.

##ProcessQueue fields
###bucket_queue
This is the place where everything that has been queued up goes. Note that this ArrayList will only contain files which are currently stored on disk - if an item is currently uploading it won't be in here (yet) and if an item is being downloaded from YouTube then it will in the `bucket_youtube` list until the download finishes.

###bucket_played
When an item starts playing, it is removed from `bucket_queue` and placed into this list. It is wiped at the end of each bucket and is used to determine which users have not had an item played this bucket. The last element of this ArrayList will always be the currently playing item.

###bucket_downloading
This ArrayList keeps track of the YouTube videos which are currently being downloaded. This allows the music-get front end to notify users of videos they queued which are still processing. Items are removed from this list when the download completes (or fails).

##Functions
###next_item
This function is used to determine which item in the queue should be played next. The approach adopted by music-get to item scheduling is that of a round robin approach. Each user will have an item played before any user gets a second item played, and so on. Firstly, any items in `bucket_queue` which share an IP address with an item in `bucket_played` are discarded, then the first queued item that remains is returned. If this method is called when there are no remaining queue items which do not share an IP with an item already played, the `bucket_played` ArrayList is emptied and `next_item` will call itself and return the first item in the queue.

###set_played
This method moves a `QueueItem` from the `bucket_queue` list to the `bucket_played` list. It is called when an item is about to be played.

###delete_item
This function removes an item from `bucket_queue`. It is called by the remove endpoint.

##Moving On
Take a look at [[Playing Files|Playing-Files]] for an explanation of how music-get actually plays items in the queue.