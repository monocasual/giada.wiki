Discussion here: [https://github.com/monocasual/giada/issues/375](https://github.com/monocasual/giada/issues/375)


I feel that an editable space for gathering all MIDI enhancements would be really desirable.
Many changes that are already accepted, or merely proposed by me so far, often rely on other changes being made first.
I think this situation calls for a firm definition of what needs to be done, in what order, and how.

## Layer Stack

![](https://user-images.githubusercontent.com/44300715/89776113-81609300-db09-11ea-98b2-cf76041a4702.png)

This picture might be intimidating at first, but gets clearer as one learns about its building blocks.
Frankly, this architecture is not really a _stack_, as it tends to exapnd in a _star_ shape, with midiDispatcher as its central node.

### 1. midiDispatcher - Message relay

The central point of this architecture is midiDispatcher - a module that relays _ALL_ MIDI messages in Giada, both exchanged with outside world, and internally.
Thus, all MIDI messages received from external ports, or sent by any Giada module, go straight to midiDispatcher.

Note that due to its central position in the architecture, all future modules handling MIDI messages will simply be connected to midiDispatcher, without major changes to the MIDI enigine.
I promise. 

midiDispatcher does a very simple job of comparing received message with its internal table of recipients, and forwarding it to all modules that previously registered themselves as a receiver of such message.
midiDispatcher will send the message to all recipients that accept messages from said sender and fits to a specified message filter.
The latter offers pretty much unlimited MIDI message filtering possibilities, as it is based on a masked binary comparison.

In other words, it's a responsibility of a recipient or sender to "register" or "unregister" themselves for taking part in MIDI communication system.
Each registration entry should contain a well-defined message types accepted, accepted senders, a point where they should go, and optionally a right to be an exclusive recipient of some commands from some sources (with top priority).
With this thing in place, many recipients will be free from messages they don't want and simplify logic of non-midi-related modules. 

midiDispatcher shall also support sending direct MIDI messages (without coinsulting its internal tables).
Finally, midiDispatcher shall never send any given message more than once to a recipient or back to its sender, even if Dispatcher tables have valid rules for that.


### 2. midiMsg - a MIDI Message class

All internal MIDI messages in Giada are foreseen to be represented as instances of an unified class of any possible MIDI messages - for any possible future use, and of course, simplicity.

This being said, midiMsg instances will contain primarly two chunks of data: A message vector and sender information.

It has been analysed whether midiMsg should contain a pre-parsed message, but with so many MIDI message types, including those that we don't currently plan to implement, and future types that might as well pop up, it has been decided that it's for the best to let the sane receiver parse the message for itself. 

To makes matter even easier, however, midiMsg shall implement a bunch of functions for extracting the most typical data from the MIDI message, like Note Number, Note Velocity, CC value, etc.
Nevertheless, it's completely up to a receiver's code whether to use them or not.

Finally, message sender's identity shall be stored in the message so midiDispatcher can efficiently relay them whereever they are anticipated.
More on addresing later.

One note though: An assumption is made that midiMsg always carries a valid, complete, single MIDI message.
It is a responsibility of all message senders to send valid MIDI messages ONLY.


### 3. midiSocket - Module interface to MIDI communication system

(Deprecated; Instead, each MIDI-aware module should contain midiReceive and midiSend methods, either calling or being called by midiDispatcher).

### 4. midiPorts - Direct interface to RtMidi (based on kernelMidi)

MidiPorts shall be a simple backend for MIDI communication with external world - virtual or real MIDI devices out there.

midiPorts are expected to handle opening output ports on every demand, especially if previous attempts failed.
midiPorts should also periodically (5s?) retry opening all input ports that failed to open so far.

Once a given port is open, it should stay this way until Giada exits or MIDI configuration changes.

Since midiPorts will solely rely on RtMidi library, it may need an implementation of General MIDI standard mandatory features that RtMidi may not implement (it's hard to tell since RtMidi docs are, well... vague).
The expected enhancements include: support for Running Status, RealTime messages stuck in the middle of other messages, buffering messages that came in parts. 

In the future, similarly, it will be possible to implement Running Status for outgoing messages, but it's not anywhere near the top of the list.

### 5. midiController - Musical controller hub

NOTE: This is completely unrelated to existing midiController.cpp.

This is a vastly extensive topic that got a wiki page on its own:
[https://github.com/monocasual/giada/wiki/midiController-in-greater-detail](https://github.com/monocasual/giada/wiki/midiController-in-greater-detail)

However, the main goal here is to take over the MIDI controller related code scattered all over the place.
Except from that, it should also provide _logic_ to external MIDI controllers, especially the physical ones.

Some of the code that already exists and should end up here include MIDI learning, channel control, lightning messages, and creating appropriate bindings of MIDI channels to midiPorts in midiDispatcher.

The "logic" part is getting complex and thus was explained in greater detail in a separate article.
In a nutshell, the idea is to develop an elastic, generalized definition of physical MIDI controllers, so Giada may make educated guesses about their typical use.
For example, a keyboard controller may be safely assumed to be a MIDI channel input.
A long row of glowing buttons is a perfect fit for an action editor, etc.
None of that is meant to force a user into a predefined workflow.
The point is to offer decent defaults and vastly minimize time needed to set all this up.

Lightning is a big part of providing logic to MIDI controllers - thanks to that, it will be possible to offer far more features, using controllers that otherwise serve a single purpose, as long as someone set it all up manually.

midiController shall receive "state" messages from Sample/MIDI channels to be aware of their situation and not thrash them with polling.
In return, midiController should influence Giada channels by issuing channelEvents to mixer using glue functions.
Channels shall receive MIDI messages directly only if they do not concern control (basically they will get NoteOnOff and some CC). 

### 6. midiClock
midiClock won't work as a Master OR Slave in synchronization scheme. Rather than that, midiclock might as well be seen as a module that can act as both at the same time.

There are a few MIDI standards that can be used for syncing with software and gear, but for the sake of limited time and effort, we'll focus on two already supported: Midi Clock (MC) and MIDI Time Code (MTC).

Rather than being Master or Slave, midiClock will support and respect incoming sync signals of any supported kind, unless set otherwise by a user. However, all the remaining sync standard signals will be internally generated and passed to midiDispatcher, so all possible sync signals will be available for use on all possible MIDI outputs.

There are scenarios that might use both receiving and sending sync.
One I can think of is when MTC sync is arriving from some other application.
Meanwhile, some physical controllers would still happily use MIDI Clock pulses for keeping track of tempo. 

midiClock, acting as a slave of external sync signal, should of course do stuff like changing transport states, BPM and currentFrame to keep in line with received messsages.

To make things nice and easy, I think it's completely viable to let midiClock autodetect sync type at all times (MC vs MTC).
Since midiClock will get all clock signals from Dispatcher anyway, a user might not need to select a specific clock source port either - unless there is only one clock source, midiClock can perform autodetect very easily, and that's a proposed default setting.


A quick lesson about MC and MTC frames:

MC frames are actually a few types, all of which are RealTime.
MC "Beat" frames are sent 24 times per each beat, in uniform time intervals, thus providing precise tempo information and keep everything nice and synced.
Some more frames are specified, like "play" and "stop", that offer full synchronization data. Thus it is preferred way of syncing with external signals.

MIDI standard also offers a System Common message "Song Position Pointer", which is arguably a part of MC specification.
This message returns a song position in quarter-beats and only when synchronization source decides to skip to some other part of a song.
Note that its capacity is limited to 14-bit integer, which translates to tens of minutes, depending on tempo.

MTC are timeframes - a playhead position of a current song in time units.
It is hardly translated into Giada environment since this is more of a looper with no song-like features.
However, assuming that the tempo is known, such signal can still be used for synchronization, as long as tempo is not a subject to change.
In this scenario, a correct current frame must be calculated, assuming that the first frame in loop is the first frame of a song.

It is still debatable whether Giada should send MTC incrementing from the last "Play" event, or reset its internal clock on each loop. Both approaches may serve different purposes. Ableton treats these two modes as options.
Similarly, it is unlear if and how to handle SPP message. Additionally, how to handle SPP overflow which is possible on any jam session event. The baseline is to skip SPP implementation.


### 7. midiDevice

_midiDevice_ would be an entity supporting incoming MIDI events that are global, or affect the program itself in any way.
The obvious example are currently supported global midi bindings.

But this can expand much further.
_midiDevice_ could act as a, well, MIDI device that is Giada itself.
We can define a bunch of commands, still complying with MIDI standard, to do some extra stuff in Giada, or use existing commands, like "Song Select", or "Reset".

On the other hand, we prefer binding existing keys and knobs to functions in Giada, and it's hard to force hardware equipment to send new commands.
It is quite possible with OS though, and maybe this is a viable alternative against developing a full blown API.

Anyway, in order to accept custom messages, one must obtain a hexadecimal manufacturer ID licensed from MMA.
OR use this:

`Educational Use  0x7D`

"This ID is for educational or development use only, and should never appear in a commercial design."

So unless Giada stays non-commercial, I guess we're free to use it.
Another permitted possibility is to use one of the existing vendor's ID, if we are willing to use a subset of their custom commands, however no other custom command can be introduced in this case.

### 8. midiLearner

_midiLearner_ is yet another module, which is supposed to take over the MIDI learning, a mechanism where an end user can create bindings of Giada features to physical MIDI controllers.

Currently it is located in midiDispatcher, along with handling global and channel messages. Since both global and channel messages will be dispersed among other, new modules, learning should get a place on its own, as it might be used by two or more modules of a new architecture.

## Multiple input/output port operation

Since Giada has been built around an assumption that there is only one MIDI input and output, up to date there are no special mechanisms that distinguish between ports.
Thus, this approach must be defined from scratch and implemented everywhere it applies.


### Addressing

After a lenghty analysis of this topic a number of solutions have been proposed.
Some problems have been identified, including the following:
* Saving and loading serialized objects with pointers in them is a very painful process
* A mechanism of calling a channel by its ID is already implemented
* Built-in modules in Giada can have any addresses since they will be fixed anyway
* MIDI ports, interfaced by RTmidi, can be distinguished only by their name string, their numbers may change over time
* It'd be nice to have virtually unlimited address space for future uses (for example spawning JACK MIDI ports for separate channels)

Thus, it is currently a baseline solution to apply _string-based addresses_, both into inernal affairs of Giada MIDI subsystem, and savefiles.

Here are the super simple syntax rules:
* Each address must start with a single character prefix followed by a semilocon
* Prefixes include _p;_ for ports, _c;_ for Giada cheannels and _m;_ for internal Giada modules
* Port addresses should be equal with port names provided by Rtmidi
* Channels shall be addressed by their IDs, which are unsigned integers (like "c;123" or "c;00000123")
* Modules shall assume fixed adresses equal to their respective _*.cpp_ filenames (like "m;midiDevice") 

### Global MIDI configuration

First things first, MIDI input and output selection boxes indeed should stay, but with a few important modifications:
* Both of them must provide multiple selections (sort of whitelisting, to not bloat lists with zillion unwanted, software-created MIDI ports)
* Items that were previously used but are not present in the system at the time of configuration, should be remembered, visible and selectable (A device or other program can show up later). They could be marked as "not present" or anything similar.

Global bindings may stay they way they are currently, but each field must also represent a source port of a signal. 
However it would be awesome to offer bindings right in GUI by means of some sort of magic shortcut using a mouse.

### Clocking

The basic idea here is to always maintain MTC and MC clock signals in the Dispatcher.
If any module or port is interested in sourcing it, it might add itself to midiDispatcher table as a recipient and use it.

Incoming MTC and MC clock signals from external ports naturally will end up in the Dispatcher (unless suppressed by user configuration).
Once midiClock detects clock signals from the outside, it will cease sending its own clock signals of the given type.
It will never catch its own MC or MTC frames since midiDispatcher is not allowed to send messages back to its senders.

The GUI part is not yet strictly defined, but the baseline is to allow for manual configuration of the following features:
* MIDI Clock input port (none, one of selectable ports, auto (listening on all ports))
* MTC output ports
* MC output ports

Note that MC and MTC signals can be routed to many recipients.
It may become a well regarded translation feature.

### Learning

Learning will be taken over by _midiLearner_, a dedicated module for receiving a user-generated MIDI signal from the controller, upon request.

The only change around here, concerning multi-port operation, is to convert all MIDI learn settings into a string containing input port and flattened midiMsgFilter, that can either handle a specific MIDI message or a subset of them.

In order to enable a user to make proper bindings during a play time mayhem, MIDI Learn should be limited to _p;_ addresses only (ports), and NoteOnOff, and CC messages.
_midiLearner_ is also expected to ignore slight changes of CC signals, as some physical controllers with potentiometers tend to randomly send redundant CCs at close value range, due to internal noise. That may lead to numerous false bindings.

### Channel inputs and outputs

Again, for maximum flexibility, it is assumed that channels can have unlimited inputs and outputs in terms of MIDI signaling.
This can be achieved by extending _Setup MIDI input/output_ dialog windows with appropriate settings.
Note that Giada's MIDI channels are expected to act as selectable, autonomous MIDI outputs as well.

Under the hood, fortunately, this will be handled by midiDispatcher only.
It will be very easy to save and restore those bindings.


## Implementation

**The intention of this section is to document current state of work, as well as outline the future plans for implementation.**
The already implemented stuff will be marked in **bold**.

### MidiMsg

A **MidiMsg class** contains the following:
* string **m_sender** (in a previously discussed String Address Format)
* std::vector<unsigned char> **m_message**  (original message)

Class Member Functions

* **getMessage**, **getMessageLength**
* **getMessageSender**
* getChannel, getCCchannel, getNoteChannel
* getNoteNumber, getCCNumber
* getNoteVelocity, getCCvalue
* getPitchWheelValue
* getMC (Start, Stop, Continue, Clock)
* **getByte(n)**, getSysExByte(n)
* getMTC

A bunch of functions for building midiMsg instances from integers.
Constructors, right?

* **MidiMsg() = delete;** <- no default constructor
* **midiMsg(string sender, vector<unsigned char> msg)** 

(Can we make constructors with custom names like the following?)
* midiMsgNoteOn(string Sender, int channel, int note, int velocity)
* midiMsgNoteOff(string Sender, int channel, int note, int velocity)
* midiMsgCC(String Sender, int channel, int value)
* midiMsgMTCQF (Quarter frame)
* midiMsgMTCFF (Full Frame)
* And more that will prove themselves useful

All constructors should apply fixes such as NoteOn with Velocity = 0 => NoteOff.

### midiPorts

midiPorts has a few fixed objects:
* **midiOut_** and **midiIn_** - RtMidi objects used for maintenance only
* **outPorts_**, **inPorts_** - port names mapped to RtMidi objects representing each open port

I ultimately aim to have a working set of the following functions:

* **getInDevices**, **getOutDevices** - list available ports with human-readable names, both for addressing and GUI stuff
* **getInDeviceIndex**, **getOutDeviceIndex**

* **_callback** - a single callback function for input RtMidi ports - all of them. 

RtMidi allows for sending an extra portion of data (_userData_) to callback every time it is run, a separate one for every port.
We shall use this field to notify _callback_ where did the event come from, simply by sending a port's name along.

`void RtMidiIn::setCallback (RtMidiCallback callback, void* userData = 0) `

_callback_ should also handle stuff like checking message integrity, Running Status etc.
If the message is OK, _callback_ should pack the message into midiMsg instance and send it to midiDispatcher directly.

* **midiReceive(MidiMsg mm, string recipient)** - a method for sending data _out_ to output ports

This is not a mistake - it merely follows the convention of naming midiReceive and midiSend functions relative to midiDispatcher.

This method should accept a port address, strip off the actual port name, and send it to an already open port.
If it's not open yet, it should always try opening that port at this point. 
Another argument is a midiMsg of course, which contains a ready-made message vector that Rtmidi happily accepts.

Once _callback_ is done receiving and verifying a message, it is simply forwarded to midiDispatcher using this method.

* **_openInPort**, **_openOutPort** - exactly what it sounds like
* **_closeInPort**, **_closeOutPort** - gracefully close a selected port, or all ports

### midiSocket

(Deprecated - all modules should implement at least midiReceive methods.)

### midiDispatcher

A **dispatchTableItem** class containing:
* vector<string> **m_senders** - a list of all accepted or excluded senders, can be empty
* bool **m_whitelist** - defines whether _senders_ is a whitelist or blacklist
* midiMsgFilter **mmf** - an instance of _rMidiMsgFilter_ class, defining what messages are to be forwarded
* string **m_receiver** - a message destination address

The key tables:
* vector of DispatchTableItems **dispatchTable** 
* vector of DispatchTableItems **dispatchTableEx** - a table for exclusive recipients of certain messages.

_DispatchTableEx_ should be consulted first, and if there wasn't any match, the message should be relayed according to _dispatchTable_.
More than one match in dispatchTable is permitted and executed.

And a bunch of functions:
* **dispatch** - THE function to send messages with. Should look up its tables and pass it around, or to a specified recipient.
* reg - adds a new entry to its internal tables
* unreg - removes a specific entry from tables, or all entries related to a specified address. Should not complain if there was nothing to remove from the tables.

**MidiMsgFilter** is a class of objects that allow for almost unlimited flexibility in filtering incoming MIDI messages in terms of their content. It should contain:
* vector **m_template** - a vector of bytes, with corresponding bits that are anticipated
* vector **m_mask** - a vector of binary mask of relevant bits. Bits set to 1 in Mask are compared between Template and input Msg. Bits set to 0 in Mask indicate bits that can have any value.

The reason for this is that MIDI messages often have valuable information, like channel number, stored in a nibble of some byte.
After all, MIDI standard tend to revolve around binary masks.

The most common filters will be defined in a header file (?) for later use, like CC, NoteOn, RealTime (Clock) etc. 

midiMsgFilter also implements a function that checks a midiMsg for a match.


## Changes in GUI

A new MIDI engine itself does not change much in terms of user interface, but a few of new features will.

As discussed earlier, the MIDI engine is expected to allow creating connections with all ports that are whitelisted.
The reason for that is simple - there may be a ton of other ports created by other software that we don't want as an option.

First of all, I think that all Giada channels capable of receiving MIDI (MIDI channels, but possibly Sample channels in future as well), should have an option of selecting an input port on per channel basis, pretty much just like MIDI channel can be selected for each.
This whay, if I own a MIDI keyboard and MIDI drumpads, I can select which controller controls what.
Moreover, their output should be routable to any output port as well.
Finally, all MIDI channels may act as input or output ports for other MIDI channels (thinking "Instrument Mode" here!)

It resembles the idea of "Routing matrix" that was mentioned on the forum some time ago.
Perhaps this is also a sensible representation of connections that might be added later.

If it comes to clocking, as mentioned earlier, it is safe to assume that clock type autodetection is so easy to implement that there is no need to ask user about that.
Moreover, autodetection is also very easy to do unless there is more than one clock source available in the system.
Both types supported as of now (MC, MTC) may be routed to any output port.

Considering the forementioned points, all that MIDI setup should contain after the overhaul is:

* MIDI engine
* MIDI ports whitelist (devices we want to listen to for whatever purpose)
* Default MIDI channel input port / channel
* Default MIDI channel output port
* MIDI clock input (none, auto, [list of available ports])
* MIDI MTC clock outputs (multiple selection of ports)
* MIDI MC clock outputs

MIDI and Sample channels (if applicable) should get an update of their MIDI setup dialog:

* A single MIDI setup dialog rather than input and output separately (Typically both are configured at the same time),
* Input and output ports selection (multiple in both ways),
* Input channel selection (a specific channel number or "any"),
* [Option] Convert input to channel number ([1-16], do not convert)
* Binding options

Action Editor needs an upgrade too:

* Multiple MIDI channel representation
* Extra timelines for Pan, tremolo, pitchbend etc (including custom CC timelines)


## Implementation stages

As a rule, each stage, once is finished, must be of a release quality, so it can be merged into Master without breaking stuff

### Stage 1 - upgrade kernelMidi to midiPorts; midiMsg

This stage has been completed.

In terms of communication with outside world, _kernelMidi_ should be eventually replaced with _midiPorts_.
Still only one input and one output port should remain.
_kernelMidi_ should stay at this stage for handling note and lightning messages as it used to, but using _midiPorts_ as its backend.

This calls for implementation of _midiMsg_ along, but with a compatibility functions with old ways of passing midiEvents around (or conversion of everything into _midiMsg_, whichever seems easier).

_midiPorts_ should implement:
* creating and maintaining multiple in/out port pairs. Up to two will be created, for currently supported MIDI input and output.
* a Zero Velocity fix: NoteOn with velocity = 0 -> NoteOff.
* dealing with running status

Stage 1 checklist:
* **midiPorts provides a list of available external ports (for config window etc)**
* **midiPorts creates connections to one or two external ports (depending on settings)**
* **kernelMidi sends data using direct calls to midiPorts (later to be used by midiDispatcher)**
* **kernelMidi receives information using its callback function, but called by midiPorts instead of RTmidi.**
* **input port and output port are stored in conf by name rather than number**

### Stage 2 - midiController, midiDispatcher, midiLearner and midiDevice

I think there is no way around it, all should appear at the same time.

_midiDispatcher_ should be configured with hardcoded bindings, covering current communication inside Giada.

The previous midiDispatcher will be divided into three parts:
* midiContoller will handle channel-specific communication and lightning,
* midiDevice will handle global MIDI bindings (transport, volume etc)
* midiLearner will offer a MIDI interface for learning.

The legacy code will be copied to a maximum extent, and only necessary adjustments will be applied to make this thing work.

Still one input and output port though.

Stage 2 checklist:
* midiController, midiLearner and midiDevice should get their fixed MIDI addresses, and ports in midiPorts be independently addressable as well.
* **midiDispatcher should be functional and be able to resolve addresses to all existing modules,**
* A midiController stub will do whatever midiDispatcher did with the channels up to date (copy/paste the code).
* midiDevice will take over the portion of code from old midiDispatcher than concerns the global MIDI bindings,
* midiLearner will capture the next message with the highest priority, thus enabling the learning capability.
* midiDispatcher's init function should create fixed bindings for midiPorts, midiController and midiDevice, according to user settings 

### Stage 3 - midiClock

A new midiClock module with MTC / MC master or slave support, relieving _clock.cpp_ from this chore.
New entries in config menu will be necessary to set this up.

_midiPorts_ should get an upgrade: Checking incoming messages for RealTime bytes, like Midi Clock (those CAN be placed anywhere, even in the middle of SysEx).
Should a RealTime byte occur inside a message, it should be stripped off its main body and sent to Dispatcher first.

Stage 3 checklist:
* midiClock can receive both MTC and MC clock signals of all types, and automatically determine clock source type (actually it is feasible to support both at the same time, in some cases)
* midiClock can send both MC and MTC to Dispatcher if any of those is not already present (not received from outside)
* A user can select Master or slave mode, MC or MTC type, and midiClock creates necessary bindings in midiDispatcher,
* Giada can neatly respond to tempo changes in MC slave mode (impossible in MTC), change song's bpm accordingly (PID controller?)
* Giada can do playhead jumps on MTC command.
* A selected clock type is available at the user-selected MIDI output
* A selection between "per loop" or "per song" MTC Master modes is present

### Stage 4 - Multiple MIDI ports support

With stage 1 ready, multiple ports can be created for handling all sorts of stuff - where does clock come from, which port is an input of a MIDI channel etc.

This will also involve some tinkering with GUI.

Stage 4 checklist:
* A menu option for selecting (whitelisting) all desired connections with outside world (physical controllers, other programs etc)
* A list includes ports that are not present but once were available and used, a bit like Wi-Fi managers do (a port may show up later, as some other program launches)
* Ports that are not available at a time should be clearly marked as unavailable in config window's ports list
* midiPorts shall periodically retry connecting to the port that is used in midiDispatcher tables but seems to be unavailable
* Channel's MIDI settings dialog should include input and output ports
* Bindings must be stored along with a port number of message source


## Stage 5 - midiController - basic stuff

Channels should start accepting MidiMsg instances and parse them on their own.

_midiController_ should take over creation of channel <-> _midiDispatcher_ bindings, that were previously hacked in Stage 2.

Lightning support should go here, hence completely removing _kernelMidi_ at this point. 

Channels should report their status to _midiController_, so it can create relevant Dispatcher registrations and lightning feedback.

### Stage 6 - Expanding giadamap format, updating existing ones + a new one

A support for "controller modes" should start with a good definition of what controllers can do and how do we code it into a neat human-editable file.
A definition of these things will take a lot of time, and will probably be created in advance.

I think giadamaps might get scrapped in favour of a new, more low-level format, essentially a protocol description.
For example, instead of defining what bytes must be sent for "stop" event, let _midiController_ know how to turn red light on, and handle it itself. 

Also, more elastic message templates should be in place, we don't know what's behind the corner.

Giada should be able to read these files at this point, but still do nothing about it.

Can't wait to make a giadamap for [Livid CNTRL:R](http://lividinstruments.com/products/cntrlr/)!

### Stage 7 - midiController - transition to new giadamaps

At last, we give _midiController_ a touch of "intelligence".
Using only information about the controller's capability, _midiController_ should be able to handle lightning, auto binding of channels to controller buttons, auto binding controllers to Giada channels and whatever else we think of.

At this points, users might start to notice any difference :D

This should be developed with Controller Modes in mind, just assign them all to a single category "generic" for now.

### Stage 8 - midiController - Controller Modes

At this point controller modes should already be well defined (stage 5).
It's time to actually implement them.
Enough of boring Launchpad merely for starting and stopping loops, let's use it as a drumpad, keyboard, faders and more!

midiController should be able to switch controller modes according to circumstances in GUI.
#221 would be really handy.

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
6. Does Rtmidi return the same Port name string on all platforms and MIDI systems?

### Answers

1. n/a 
2. n/a
3. Gain inspiration from existing WITH_VST chunks of code
4. Yes, public objects should be hardened against multithreaded manipulation. MIDI engine should always interface with namespaces outside giada::m:: through glue, both ways.
5. Partially, it can create RtMidiIn/Out objects that are not "open". Those can be used for gathering system information, but are not visible in a patchbay.
6. Doesn't matter unless it always returns the same string.


## Near future TODO list
- Make current state of work compilable (possibly by finishing Stage 2)
- Update wiki
- Apply Ronan's suggestions from his review
- Review existing code in terms of pointers and references in function parameters (prefer const &)
- Harden public objects against multithreaded access
- Rebase if Ronan's log enhancement is merged
- Add comments and logging to existing code
- Fix Travis complaints, if any

## Resources

* http://midi.teragonaudio.com/tech/midispec.htm - A great MIDI protocol specification (unofficial though)
* https://www.cprogramming.com/tutorial/function-pointers.html - An article about function pointers (for midiSocket)
