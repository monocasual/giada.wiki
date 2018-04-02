--- WORK IN PROGRESS ---

## Abstract
Expose part of the core functionalities of Giada through a public programming interface (API). 

## Benefits

* Ability to control Giada via scripts, other external programs, command line tools;
* headless mode for remote control;
* additional/optional/alternative UIs, e.g. mobile controllers, browser-based interfaces, ... .

## Requirements

* Lightweight, as much as possible;
* No funky dependencies;
* Cross-platform (Windows, Linux, macOS);
* C++11 compliant;
* Easy to maintain. 

## Possible implementation #1: REST-like language-agnostic API

Use a third party library or framework to bring RESTful functionality to Giada, which would turn it into a lightweight REST server. Once launched the main application, programmers would then connect to Giada to make REST-like calls (e.g. `POST giada/channel/13/volume 1.0`). 

### Pros
* Language-agnostic. We expose the APIs, you can use your favorite language;
* quite lightweight (lighter than option 2);
* web-friendly. It's easy to build remote, web-based interfaces.

### Cons/doubts
* Is the HTTP/s thing a bit of an overkill?
* How to handle the asynchronous part?
* How to handle input/output data? Will JSON do the job? (We already have a nice JSON parser, this might be a pro bullet).

### Resources

http://pistache.io/  
https://github.com/corvusoft/restbed  
http://cpp-netlib.org/ (dead?)  
https://github.com/Stiffstream/restinio (c++14)

## Possible implementation #2: [XYZ language] bindings

Embed an interpreter for a scripting language (to be defined). Scripts will be parsed by Giada and executed. Programmers will deal with Giada objects and functions translated into the scripting language of choice (e.g. Python: `giada.get_channel(13).set_volume(1.0)`).

### Pros

* Probably easier to map C++ -> XYZ language than option 1, especially in terms of data exchange;

### Cons/doubts

* Which interpreter to choose? Python, LUA, JavaScript? Why one over the other?
* not lightweight. It requires a full interpreter;
* not language-agnostic.

## Possible implementation #3: language-agnostic API with raw TCP sockets 

Similar to option 1, but we code the whole thing manually with no third party libraries involved. 

### Pros

* This is the most lightweight solution, no dependencies required;
* Network-ready (as in option 1, yet less out of the box);
* Language agnostic.

### Cons/doubts

* Low level. It forces us to deal with sockets and such;
* Not portable;
* Probably harder to expose Giada methods and objects (i.e. define the protocol);

### Resources

https://stackoverflow.com/questions/2952733/using-sys-socket-h-functions-on-windows  
http://beej.us/guide/bgnet/html/multi/clientserver.html