--- WORK IN PROGRESS ---

## Abstract
Expose part of the core functionalities of Giada through a public programming interface (API). 

## Benefits

* Control Giada through scripts, other external programs, command line tools;
* headless mode for remote control;
* additional/optional/alternative UIs, e.g. mobile controllers, touch devices, ... .

## Requirements

* Lightweight, as much as possible;
* No funky dependencies;
* Cross-platform (Windows, Linux, macOS);
* C++11 compliant (or above);
* Ease of maintenance.

## Possible implementations

There are basically three ways of doing this. Option 1: provide a set of **language-agnostic API**; option 2: include some **[xyz-language] bindings**. Option 3: **TCP sockets**.

### Language-agnostic API

Use a third party library or framework to bring RESTful functionality to Giada, which would turn it into a lightweight REST server. Once launched the main application, programmers would then connect to Giada to make REST-like calls (e.g. `POST giada/channel/13/volume 1.0`). 

#### Pros
* Language-agnostic. We expose the APIs, you can use your favorite language;

[TO-DO]

#### Cons/doubts
* Is the HTTP/s thing a bit of an overkill?
* How to handle the asynchronous part?

[TO-DO]

### [XYZ language] bindings

[TO-DO]

### TCP sockets

[TO-DO]