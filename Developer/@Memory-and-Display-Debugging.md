## Collection of Memory and Display Issues

Compiling them under one entry because they may have interrelated causes!

### Networking
* [Devices out of Sync](#102)

### Graphics
* [Agent Loses Texture](#103)
* [WebGL Context Lost](#112)

### Memory
* [Out of Memory on Digital Ocean](#111)

```
RAW DUMP OF THOUGHTS FROM 4/29

Texture loss may be due to:
* running out of GPU resources/memory
* * Chromebooks probably have less GPU than our laptops
* memory leak in use of GPU resources
* failure to deallocate all elements that use GPU resources

WebGL Context Loss
* This sounds like a disappearing texture buffer as a result of a PIXIJS call.
* Instrument the calls to PIXIJS to see if they get any errors
* Check the Chrome Performance monitoring tab to see GPU uses

Devices out of Sync
* Check the Chrome Performance monitoring to see if frames are colliding
* Backpressure on sockets not being processed fast enough on client

Out of Memory on Server
```


## Attempted Fixes
* Reduce inspector update frequency to once per second should reduce traffic 30x.  f4279f8a2774e9cc8072c0bcc54fb2f3bb55da70

--- 
# Reference

* [Backpressure Explained](https://medium.com/@jayphelps/backpressure-explained-the-flow-of-data-through-software-2350b3e77ce7) - for a refresher
* [Implementing Streams handling backpressure](https://medium.com/swlh/using-streams-efficiently-in-nodejs-3ef0d9df7a0e) - Has some source code to investigate, though it doesn't quite handle our situation
* [Terminal Kit](https://github.com/cronvel/terminal-kit) - This is an ncurses-free implementation of color + row/column addressable terminal which will be useful in instrumenting our sockets to observe backpressure in real time