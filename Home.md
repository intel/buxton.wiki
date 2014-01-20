Welcome to the buxton wiki!

Throwing my design for non blocking here for review, sorry not man page form yet but perhaps some scribbles eventually for example code. Note this is what I consider to be for v1, improvements will of course be added but this outlines how to get our requirements for v1 satisfied. Comment in line, maybe in red =).

(Note branch dbusify will be the place to be to check in on my changes, almost have the first stage complete)

Nonblocking switch stages:

1) Client via libbuxton sends msgid in message, server replies with the same msgid in its response. This will be a new u64bit value in front of the payload.

2) Daemon function return will be the following:
* (un)set_value, (un)set_label, unregister_notification - BuxtonControlMessage=status, data[0]=indicator, data[1]=key
* get, get_label - BuxtonControlMessage=status, data[0]=indicator, data[1]=key, optional data[2]=value
* register_notification - BuxtonControlMessage=status, data[0]=indicator, data[1]=key
* notify - BuxtonControlMessage=notify, data[0]=key, data[1]=old_value, data[2]=new_value
* list_keys - BuxtonControlMessage=status, data[0]=indicator, optional data[1..]=key

3) Client can pass handler functions to API calls to daemon (get, set, etc) that will cause the msgid to be stored into a hashmap as a key (two hashmaps will exist one for notifications and one for all other message types) with a struct value of timestamp and function pointer provided by the client. Every time that a function is called that stores to this has the non notify hash will be walked and any timestamps that are passed TIMEOUT will be tossed from the hashmap. The library will then call this function with the deserialized data. These functions will also need to be made thread safe in order to avoid multithreaded clients corrupting the per connection hashmaps.

4) Change socket to non blocking after accept. Add a _write helper function to handle -EAGAIN looping and write failure modes. Fixup read calls in daemon and client to handle EGAIN reads after poll. Change client to add helper function that polls after write call to server and then calls a function to reads data off the fd and pass that data to the registered handler for that message.

5) Add non blocking modes to client requests. After _write, function returns and client can poll on its fd. Client can then call helper function that reads data off the fd and then dispatches data to function handler passed on the request.