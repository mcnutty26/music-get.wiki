After the web server has been set up, the remainder of `MusicGet.java` is used to repeatedly retrieve the next item in the queue and play it using the MPlayer media player. The first thing to do is to check that the queue isn't empty. If it is then calling `next_queue` will return an empty instance of `QueueItem`:

```java
QueueItem next_item = process_queue.next_item();
    if (!next_item.equals(new QueueItem())) {
```

We then set the item to played and invoke MPlayer with the name of the file on disk. Passing the `-fs` flag to MPlayer causes it to play in full screen, and the `-quiet` flag stops it from printing out information to STDOUT every second. Allowing MPlayer to do this will fill up the output buffer and cause it to hang. Finally, the `-af` flag tells MPlayer that it should be using the audio filter that comes after the flag, in this case it's volume normalisation.

```java
process_queue.set_played(next_item);
Process p = Runtime.getRuntime().exec("timeout " + timeout + "s mplayer -fs -quiet -af volnorm=2:0.25 "
    + System.getProperty("java.io.tmpdir") + directory + "/" + next_item.disk_name);
```