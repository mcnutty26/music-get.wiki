So, the front end has sent us a request. Where does it actually go? The back end is bound to port 8080 and uses Jetty, which is a Java HTTP server project by the Eclipse Foundation. The `StartServer` class is used to spool up a new web server. In `StartServer.java` music-get creates and starts a Jetty instance with the following code:

    Server server = new Server(8080);
    server.setHandler(new ProcessServer(process_queue, directory));
    
and then

    server.start();
    server.join();

Jetty is run in a separate thread to the rest of the program to allow it to handle requests without interfering with other functionality (and vice versa). You'll notice that we pass in a new instance of `ProcessServer` when we set the handler for the server - this tells Jetty to route any requests it receives there. In `ProcessServer.java` you can see a number of endpoints defined in the `handle` function for different things users might want to do:

    switch(target) {
        case "/list":
            list(out);
            break;
        case "/last":
            last(out);
            break;

These are called when a request is received for [ip_address]:8080/<target>, and all interact with the queue in some way. The `list`, `last`, and `downloading` endpoints all make use of a helper function called `json_array_list` to transform an element of the queue (which is an ArrayList) into JSON so it can be returned to the user.