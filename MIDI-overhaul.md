Discussion here: [https://github.com/monocasual/giada/issues/375](https://github.com/monocasual/giada/issues/375)


I feel that an editable space for gathering all MIDI enhancements would be really desirable. Many changes that are already accepted, or merely proposed by me so far, often rely on other changes being made first.
I think this situation calls for a firm definition of what needs to be done, in what order, and how.

## Layer Stack

![](https://user-images.githubusercontent.com/44300715/89776113-81609300-db09-11ea-98b2-cf76041a4702.png)


### 1. midiPorts - Direct interface to RtMidi (based on kernelMidi)
This should handle bidirectional connections to all (user-selected) MIDI devices present in the system (All by default).
This also means parsing messages into instances of an omnipotent class (midiMsg).
Finally, should take care of low-level interpretation and validation of incoming messages (Buffering longer messages, running status, RealTime messages stuffed inside other messages etc).

If it comes to sending messages out, midiPorts should handle low-level stuff like queueing (if necessary?), or running status optimizations, prioritizing RealTime messages. 

### 1.5. midiSocket - Universal MIDI interfaces for external devices and internal entities 

Since we're dealing with MIDI communication with outside world AND various entities inside Giada (channels, clock, VSTs...), in order to make thing much easier on higher levels, each MIDI sender and receiver must have its own socket, be it a sample channel or MIDI keyboard. This way, it will be much easier to send message x to receiver y, without handling specific low-level stuff each time. It may even be used to send data between channels!

Each receiver must have its own public socket that can get called to parse an incoming message. A pointer to a midiSocket instance should act as a recipient address (please correct me if this is nonsense).

Sending should also be handled by object's own socket, that will always forward a message do midiDispatcher. However socket will have to add a timestamp (optionally) and sender's midiSocket pointer (address).

### 2. midiDispatcher - Message relay

Incoming and outgoing messages should be passed to relevant recipients. 

From the Dispatcher's point of view, for maximum efficiency, it should always have a table ready with a list of recipients of a particular message type.

In other words, it's a responsibility of a recipient or sender to "register" or "unregister" themselves for taking part in MIDI communication system. Each registration entry should contain a well-defined message types accepted, accepted senders, a point where they should go, and optionally a right to be an exclusive recipient of some commands from some sources (with top priority).

With this thing in place, many recipients will be free from messages they don't want and simplify logic of non-midi-related modules. 

### 3a. midiController - Musical controller hub

NOTE: This is completely unrelated to existing midiController.cpp.

[https://github.com/monocasual/giada/wiki/midiController-in-greater-detail](https://github.com/monocasual/giada/wiki/midiController-in-greater-detail)

According to my crazy rant [here](https://www.giadamusic.com/forum/viewtopic.php?p=2567#p2567), I believe that capabilities of any physical MIDI controller can be vastly expanded by offering different "modes" for any given controller.

Other entities in Giada, particularly Sample and MIDI channels, generally express their needs to midiController. Exceptions are welcome, however - if some channel's volume is always set by a fader in controller X, that can be specified in midiDispatcher directly.

midiController should also change controller's mode (if applicable), according to current GUI situation.

Finally, midiController shall be solely responsible for sending any feedback messages back to physical controllers (lights, motorized knobs and faders etc). 
There are two ways to achieve this, each with its shortcomings. 
* Asking around for relevant information whenever it's necessary. With large surfaces like Launchpad it means at least 64 * ~10 queries per second.
* Storing information reported, particularly by channels, for later use. My guts tell me that keeping an independent buffer of available information might be error-prone.

### 3b. midiClock
Depending on Master / Slave mode, midiClock should register itself as a sender or recipient (or both) of sync information.

Internally I think that midiClock should always generate its MTC and MC messages, unless a specific type is sourced from the outside. At the end of a day, the worst that could happen is generating sync messages that are discarded by Dispatcher.

There are scenarios that might use both receiving and sending sync. One I can think of is when MTC sync is arriving from some other application. Meanwhile, some controllers would still happily use MIDI Clock pulses for keeping track of tempo. 

midiClock should of course do stuff like changing transport states, BPM and currentFrame to keep in line with received messsages.

### 4. midiDevice

_midiDevice_ would be an entity supporting incoming MIDI events that are global, or affect the program itself in any way. The obvious example are currently supported global midi bindings.

But this can expand much further. _midiDevice_ could act as a, well, MIDI device that is Giada itself. We can define a bunch of commands, still complying with MIDI standard, to do some extra stuff in Giada, or use existing commands, like "Song Select", or "Reset".

On the other hand, we prefer binding existing keys and knobs to functions in Giada, and it's hard to force hardware equipment to send new commands. It is quite possible with OS though, and maybe this is a viable alternative against developing a full blown API.

Anyway, in order to accept custom messages, one must obtain a hexadecimal manufacturer ID licensed from MMA. OR use this:

`Educational Use  0x7D`

"This ID is for educational or development use only, and should never appear in a commercial design. "

So unless Giada stays non-commercial, I guess we're free to use it. Another permitted possibility is to use one of the existing vendor's ID, if we are willing to use a subset of their custom commands, however no other custom command can be introduced in this case.

## Implementation

Now this is tough and I would love some feedback from people who actually know C++ :D 

### midiMsg

A **midiMsg class** that would contain the following:
* midiSocket pointer **sender**
* double **timestamp** (adjusted with kernelMidi::callback "t" parameter, for later delay recalculation)
* std::vector **msg**  (original message)
* int **msgType** (NoteOn, NoteOff, CC, PitchWheel, SysEx, Clock, MTCQF, Reset...) (So far I see no use for this)

Class Functions (is that what you call 'em?)

* getChannel, getCCchannel, getNoteChannel (all the same)
* getNoteNumber, getCCNumber
* getNoteVelocity, getCCvalue
* getPitchWheelValue (Turns out Pitch Wheel is not a CC after all, but a separate command)
* getMidiClock (Start, Stop, Continue, Clock)
* getByte(n), getSysExByte(n)
* getDelay()

* ParseRaw(), creating a midiMsg instance from a std::vector (Maybe should have an option to return error if message too short, but only if we prove it necessary)

ParseRaw should also apply fixes like NoteOff when received NoteOn with Velocity = 0;

A bunch of functions for building midiMsg instances from integers, mostly for sending data out.

* createNoteOn, createNoteOff
* createCC
* createMTCQF (quarter-frame)
* createMTCFF (full frame)
* createSysEx
* create(uint8 b0, optional uint8 b1 = -1, optional uint8 b2 = -1, ...)

Although I don't like word "create" in this context.. Any suggestions are welcome.

### midiPorts

I ultimately aim to have a working set of the following functions:

* **create** - Called only by midiSocket constructor. Creates RtMidi ports (RtMidiIn, RtMidiOut) (always a pair of in and out for simplicity). Returns their pointers, so midiSocket can use these for communication.

* **destroy** - gracefully close a selected port pair (probably called by midiSocket upon its unloading?)

* **getPorts** - list available ports with human-readable names, mostly for config GUI.

* **callback** - a single callback function for RtMidi ports - all of them. 

RtMidi allows for sending an extra portion of data (_userData_) to callback every time it is run, a separate one for every port. We shall use this field to notify _callback_ where did the event come from.

`void RtMidiIn::setCallback (RtMidiCallback callback, void* userData = 0) `

Callback stuffs all incoming data to a _midiMsg_ instance and pass it to _midiDispatcher_.

* **send** - a heavily configurable method for sending data out, used by midiSocket.


### midiSocket

A **midiSocket** should be an object with a callable function, being a part of each MIDI-aware object. That function should accept a MIDI message, parse it and apply actions accordingly.

midiSocket should also have a "send" function that passes data to midiDispatcher, but adds relevant data (timestamp, sender's midiSocket pointer).

A pointer to a midiSocket will also act as a unique address to a MIDI message recipient or sender.

Upon creation of midiSocket, if applicable, a in/out port pair in midiPorts should be opened and bound to this socket.

There will be a few types of midiSockets, which should be compatible with each other in terms of input, hence always handled the same way by Dispatcher.

I'm not sure how do I implement such stuff just yet, but a few types of midiSockets are needed:

* For communication with external devices (hardware or virtual, via RtMidi)
* For applying actions to Channels
* For midiClock
* For VSTs (no idea how to do it) 
* For GUI, transport and all global affairs

### midiDispatcher

A **dispatchTableItem** class containing:
* vector of midiSocket pointers **senders** - a list of all accepted or excluded senders, can be empty
* bool **whitelist** - defines whether _senders_ is a whitelist or blacklist
* midiMsgFilter **midiMsgFilter** - an instance of _midiMsgFilter_ class, defining what messages are to be forwarded
* midiSocket **receiver** - A way to tell where exactly the message should go 

The key tables:
* list / array / vector? of dispatchTableItems **dispatchTable** 
* list / array / vector? of dispatchTableItems **dispatchTableEx** - a table for exclusive recipients of certain messages.

_DispatchTableEx_ should be consulted first, and if there wasn't any match, the message should be relayed according to _dispatchTable_.
More than one match in dispatchTable is permitted and executed.

And a bunch of functions:
* **dispatch** - THE function to send messages with. Should look up its tables and pass it around, or to a specified recipient. Returns a list of recipients.
* **register** - adds a new entry to its tables
* **unregister** - removes a specific entry from tables, or all entries related to a specified midiSocket pointer. Should not complain if there was nothing to remove from the tables.

**midiMsgFilter** is a tiny class of objects that allow for almost unlimited flexibility in filtering incoming MIDI messages. It should contain:
* vector **Template** - a vector of bytes, with corresponding bits that are anticipated
* vector **Mask** - a vector of binary mask of relevant bits.

The reason for this is that MIDI messages often have valuable information, like channel number, stored in a nibble of some byte. After all, MIDI standard tend to revolve around binary masks.

The most common filters will be defined in a header file (?) for later use, like CC, NoteOn, RealTime (Clock) etc. 

midiMsgFilter class should also implement a function that checks a midiMsg for a match (this is why I find messageType in midiMsg pointless).

## Implementation stages

As a rule, each stage, once is finished, must be of a release quality, so it can be merged into Master without breaking stuff

### Stage 1 - upgrade kernelMidi to midiPorts; midiMsg

In terms of communication with outside world, _kernelMidi_ should be replaced with _midiPorts_. Still only one input and one output port should remain. _kernelMidi_ should stay for handling note and lightning messages as it used to, but using _midiPorts_ as its backend.

This calls for implementation of _midiMsg_ along, but with a compatibility functions with old ways of passing midiEvents around (or conversion of everything into _midiMsg_, whichever seems easier).

_midiPorts_ should implement:
* creating and maintaining multiple in/out port pairs. Up to two will be created, for currently supported MIDI input and output.
* a Zero Velocity fix: NoteOn with velocity = 0 -> NoteOff.
* dealing with running status

### Stage 2 - midiSockets, midiDispatcher and midiDevice

I think there is no way around it, all should appear at the same time.

_midiDispatcher_ should be configured with hardcoded bindings, covering current communication inside Giada.

Channels will talk to their sockets, that in turn will pass data to _midiDispatcher_ from now on.

_midiDevice_ at this stage will be merely a stub, accepting MIDI commands related to transport and other currently available global bindings.

Still one input and output port though.

After this is done, some requests can be fulfilled, like CC support in Action editor, multi-channel support in MIDI chanels.

### Stage 3 - Multiple MIDI ports support

With stage 1 ready, multiple ports can be created for handling all sorts of stuff - where does clock come from, which port is an input of a MIDI channel etc.

This will also involve some tinkering with GUI.

### Stage 4 - midiClock

A new midiClock module with MTC / MC master or slave support, relieving _clock.cpp_ from this chore. Only for syncing with transport for now. New entries in config menu will be necessary to set this up.

_midiPorts_ should get an upgrade: Checking incoming messages for RealTime bytes, like Midi Clock (those CAN be placed anywhere, even in the middle of SysEx). Should a RealTime byte occur inside a message, it should be stripped off its main body and sent to Dispatcher first.

### Stage 5 - midiController - basic stuff

_midiController_ should take over creation of channel <-> _midiDispatcher_ bindings, that were previously hacked in Stage 2.

Lightning support should go here, hence completely removing _kernelMidi_ at this point. 

Channels should report their status to _midiController_, so it can create relevant Dispatcher registrations and lightning feedback.

Existing midiController and sampleController should be renamed to midiControl and sampleControl. ;)

### Stage 6 - Expanding giadamap format, updating existing ones + a new one

A support for "controller modes" should start with a good definition of what controllers can do and how do we code it into a neat human-editable file. A definition of these things will take a lot of time, and will probably be created in advance.

I think giadamaps might get scrapped in favour of a new, more low-level format, essentially a protocol description. For example, instead of defining what bytes must be sent for "stop" event, let _midiController_ know how to turn red light on, and handle it itself. 

Also, more elastic message templates should be in place, we don't know what's behind the corner.

Giada should be able to read these files at this point, but still do nothing about it.

Can't wait to make a giadamap for [Livid CNTRL:R](http://lividinstruments.com/products/cntrlr/)!

### Stage 7 - midiController - transition to new giadamaps

At last, we give _midiController_ a touch of "intelligence". Using only information about the controller's capability, _midiController_ should be able to handle lightning, auto binding of channels to controller buttons, auto binding controllers to Giada channels and whatever else we think of.

At this points, users might start to notice any difference :D

This should be developed with Controller Modes in mind, just assign them all to a single category "generic" for now.

### Stage 8 - midiController - Controller Modes

At this point controller modes should already be well defined (stage 5). It's time to actually implement them. Enough of boring Launchpad merely for starting and stopping loops, let's use it as a drumpad, keyboard, faders and more!

midiController should be able to switch controller modes according to circumstances in GUI. #221 would be really handy.

### Stage 9 - midiDevice

IF we think that's a great idea, we might expand midiDevice to accept more commands. 

### Stage 10 - get wild with new possibilities

Some ideas off the top of my head:

* Instrument and Chopper mode, driven by MIDI channels through inter-channel bindings
* Multi-button MIDI controller bindings, like Arm button + channel button = arm a specific channel
* Chord, Arpeggio, Euclidean rhythm generators, right inside MIDI channels


## Troubles to solve

1. What should create midiSockets of external devices? What should keep them for future use?
2. Should midiSockets be buffered? There are event buffers in place right now.
3. VSTs are barely touched in this document. Isn't there anything missing?
4. Is threading any of our concern?
5. Can RtMidi create ports bound to nothing? (to be connected later through JACK patchbay)

### Answers

1.
2.
3.
4.
5.

## Resources

* http://midi.teragonaudio.com/tech/midispec.htm - A great MIDI protocol specification (unofficial though)
* https://www.cprogramming.com/tutorial/function-pointers.html - An article about function pointers (for midiSocket)
