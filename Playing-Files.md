After the web server has been set up, the remainder of `MusicGet.java` is used to repeatedly retrieve the next item in the queue and play it using the MPlayer media player. The first thing to do is to check that the queue isn't empty. If it is then calling `next_queue` will return an empty instance of `QueueItem`:

```java
QueueItem next_item = process_queue.next_item();
    if (!next_item.equals(new QueueItem())) {
```

If the queue _is_ empty, then we clear out the list of played items so that it's fair game whoever gets an item played next.

```java
process_queue.bucket_played.clear();
```

We then set the item to played and invoke MPlayer with the name of the file on disk. Passing the `-fs` flag to MPlayer causes it to play in full screen, and the `-quiet` flag stops it from printing out information to STDOUT every second. Allowing MPlayer to do this will fill up the output buffer and cause it to hang. Finally, the `-af` flag tells MPlayer that it should be using the audio filter that comes after the flag, in this case it's volume normalisation.

```java
process_queue.set_played(next_item);
Process p = Runtime.getRuntime().exec("timeout " + timeout + "s mplayer -fs -quiet -af volnorm=2:0.25 "
    + System.getProperty("java.io.tmpdir") + directory + "/" + next_item.disk_name);
```

After this we wait for the item to finish playing. If the item is too long (over 547 seconds) or there is a problem with MPlayer, the `timeout` command will kill it and music-get will continue on as if nothing happened. We also delete the file from disk to prevent the computer getting cluttered up with the remains of whatever users have queued up:

```java
p.waitFor();
Files.delete(Paths.get(System.getProperty("java.io.tmpdir") + directory + next_item.disk_name));
```