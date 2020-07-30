I feel that an editable space for gathering all MIDI enhancements would be really desirable. Many changes that are already accepted, or merely proposed by me so far, often rely on other changes being made first.
I think this situation calls for a firm definition of what needs to be done, in what order, and how.

## Layer Stack

### 1. kernelMidi - Direct interface to RtMidi
This should handle bidirectional connections to all (user-selected) MIDI devices present in the system (All by default).
This also means parsing messages into instances of an omnipotent class (something like midiEvent, but universal to Giada's needs).
Finally, should take care of low-level interpretation and validation of incoming messages (Buffering longer messages, running status, RealTime messages stuffed inside other messages etc).

If it comes to sending messages out, kernelMidi should handle low-level stuff like queueing (if necessary?), or running status optimizations, prioritizing RealTime messages. 

### 2. midiDispatcher - Message relay

Incoming and outgoing messages should be passed to relevant recipients. 

From the Dispatcher's point of view, for maximum efficiency, it should always have a table ready with a list of recipients of a particular message type.

In other words, it's a responsibility of a recipient or sender to "register" or "unregister" themselves for taking part in MIDI communication system. Each registration entry should contain a well-defined message types accepted, accepted senders, a point where they should go, and optionally a right to be an exclusive recipient of some commands from some sources (with top priority).

With this thing in place, many recipients will be free from messages they don't want and simplify logic of non-midi-related modules. 

### 3a. midiController - Musical controller hub
midiController should basically manipulate midiDispatcher's Table according to circumstances: what is ready to accept commands, what commands are anticipated and what can provide them. It should also take into account modes the devices are currently in.

According to my crazy rant [here](https://www.giadamusic.com/forum/viewtopic.php?p=2567#p2567), I believe that capabilities of any physical MIDI controller can be vastly expanded by offering different "modes" for any given controller.

Other entities in Giada, particularly Sample and MIDI channels, generally express their needs to midiController. Exceptions are welcome, however - if some channel's volume is always set by a fader in controller X, that can be specified in midiDispatcher directly.

midiController should also change controller's mode (if applicable), according to current GUI situation.

Finally, midiController shall be solely responsible for sending any feedback messages back to physical controllers (lights, motorized knobs and faders etc). 
There are two ways to achieve this, each with its shortcomings. 
* Asking around for relevant information whenever it's necessary. With large surfaces like Launchpad it means at least 64 * ~10 queries per second.
* Storing information reported, particularly by channels, for later use. My guts tell me that keeping an independent buffer of available information might be error-prone.

### 3b. midiClock
Depending on Master / Slave mode, midiClock should register itself as a sender or recipient (or both) of sync information.
Internally I think that midiClock should always generate its MTC and MC messages, unless a specific type is sourced from the outside. At the end of a day, the worst that would happen is generating sync messages that are routed to nowhere.
There are scenarios that might use both receiving and sending sync. One I can think of is when MTC sync is arriving from some other application. Meanwhile, some controllers would still happily use MIDI Clock pulses for keeping track of tempo. 

midiClock should of course do stuff like changing transport states, BPM and currentFrame to keep in line with received messsages.

### 4. midiDevice
This is more of a thought experiment. midiDevice would act as a, well, MIDI device that is Giada itself. We can define a bunch of commands, still complying with MIDI standard, to do some extra stuff in Giada, or use existing commands, like "Song Select", or "Reset".
On the other hand, we prefer binding existing keys and knobs to functions in Giada, and it's hard to force hardware equipment to send new commands. It is quite possible with OS though, and maybe this is a viable alternative against developing a full blown API.
Anyway, in order to accept custom messages, one must obtain a hexadecimal manufacturer ID licensed from MMA. OR use this:
`Educational Use  0x7D`
"This ID is for educational or development use only, and should never appear in a commercial design. "
So unless Giada stays non-commercial, I guess we're free to use it.

## Implementation

Now this is tough and I would love some feedback from people who actually know C++ :D 

### midiMessage

A **midiMessage class** that would contain the following:
* string (int?) sender
* double timestamp (adjusted with callback_ "t" parameter, for later delay recalculation)
* std::vector msg  (original message, for handling SysEx with variable format)
* int msgType (NoteOn, NoteOff, CC, PitchWheel, SysEx, Clock, MTCQF, Reset...)

Class Functions (is that what you call 'em?)

getChannel, getCCchannel, getNoteChannel (all the same)

getNoteNumber, getCCcontrollerNumber

getNoteVelocity, getCCvalue

getPitchWheelValue (Turns out Pitch Wheel is not a CC after all, but a separate command)

getMidiClock (Start, Stop, Continue, Clock)

getSysExByte(n)

getDelay()


ParseRaw(), creating a midiMessage instance from a std::vector (Maybe should have an option to return error if message too short, but only if we prove it necessary)

ParseRaw should also apply fixes like NoteOff when received NoteOn with Velocity = 0;


createNoteOn, createNoteOff

createCC

createMTCQF (quarter-frame)

createMTCFF (full frame)

createSysEx

create(uint8 b0, optional uint8 b1 = -1, optional uint8 b2 = -1, ...)

Although I don't like word "create" in this context.. Any suggestions are welcome.



****

### kernelMidi

"I don't know much, but I know this":
I ultimately aim to have a working set of the following functions:

**callback_** - a collection of these, I presume. They all should call a _globalReceive_ function, passing all its arguments and sender indentifier.

_callback__ should probably handle running status, because this is a job that needs to be done per device.

**globalReceive_** - a function that parses incoming messages into a neat midiMessage instance and send everything it knows to Dispatcher.

**send** - pretty much self-explanatory, accepts std::vector with a message and recipient info (some sort of address?)

Another overload of _send_ could accept midiMessage instead of a vector.

### midiDispatcher

I'm tired, finish it later.

## Resources

http://midi.teragonaudio.com/tech/midispec.htm - A great MIDI protocol specification (unofficial though)