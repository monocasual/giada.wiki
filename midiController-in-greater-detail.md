# midiController in greater detail

My vision is to gradually build up a library of controllers specifications, vastly exapnding capabilities of current giadamaps. This way, the userbase will surely grow, having an out-of-a-box experience on hands, and a unique (hopefully good!) control scheme.

It is pretty much impossible to cover all midi controllers, including pieces that do not exist yet. However, there are some trends in building such devices, that allow us to generalize their capabilities into a bunch of _modes_.

# Modes

Modes are predefined subgroups of controls offered by a device. Each device must have at least one mode, or many modes.

Modes also will contain information about possible feedback messages to the controller. Knobs and sliders rarely will need any - but most buttons these days do have backlight in controllable color. 

Each mode may contain additional parameters, according to their type.

## Mode sets

In some cases, it is desired to define a few _mode sets_ for one device. For example, since we know there are so many uses of 8x8 button matrix, we could define a few mode sets for a single device. A user may opt out from using undesired mode sets, and choose a method of switching between them.

Some modes, however, can be set as _permanent_, and thus being excluded from mode set selection mechanism. For example, transport keys should always act the same, regardless of mode set.

Mode Sets could also be switched automatically, depending on user's actions in GUI. If, for example, user opens Action Editor and a controller with action-editor mode is available, it might switch to that mode set automatically.

## List of modes

Some controller modes I foresee now include:

* **keyboard** - a source of NoteOnOff, Pitch Bend and a few other messages, a preferred input for MIDI channels
* **knobs** - an array of knobs sending CC messages, for manipulating channel or VST parameters
* **sliders** - same thing as knobs, except they might have a different typical use
* **transport** - a collection of buttons for controlling transport
* **arrows** - buttons representing arrow keys, may be used for many things
* **generic** - buttons or knobs without a particular purpose (user must manually bind them to something)
* **channel-grid** - a 4x4 or bigger button matrix with backlights, that allow playing / stopping channels, selecting channels, and showing current channel state
* **action-editor** - at least 8x1 button matrix with backlights, used as an action editor interface
* **fake-keyboard** - any button matrix, that acts as a simplified MIDI keyboard, optionally with backlit notes in selected scale.
* **fake-sliders** - a button matrix (I think only 8x8 makes sense here), that can act as 8 faders, each with 8 values
* **mode-set** - if a device has more than one mode set specified in giadamap, a button (or a few) is necessary to switch/cycle between them. These must be permanent.

### Example: AKAI APCkey 25

(honestly I picked one at random, I don't know anything about this device)

![](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2F6be54c364949b623a3c0-4409a68c214f3a9eeca8d0265e9266c0.r0.cf2.rackcdn.com%2F991%2Fimages%2FAPCKey25_ortho_web_lg.png&f=1&nofb=1)

Clearly this controller has a few modes that can be defined:
* keyboard
* knobs (and with knob ctrl buttons present, I assume there will be much more knobs in giadamap than just 8)
* transport, or at least partially covered
* arrows
* channel-grid
* action-editor

In this case there is no need for fake sliders or keyboard, because the real ones are obviously here, although could be easily implemented as well.

In this device, there would be only two mode sets, because nearly all modes should be permanent - keyboard will always be a keyboard etc. However, a button matrix will either act as a channel-matrix or action-editor. Since there is no button left to use for switching mode sets, probably Shift+Arrows will need to do the job.

### Another example: Novation Launchpad Mini MK2

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Frockbottom-jgrcdsho1fchrsbel.netdna-ssl.com%2Fwp-content%2Fuploads%2F2017%2F06%2F81T27E7mD8L._SL1500_.jpg%3Fx74347&f=1&nofb=1)

This is nothing more than a surface with CC-emitting buttons. No logic implemented at all. All logic will be implemented in midiController then. :)

The obvious modes use the iconic 8x8 button matrix:
* channel-grid
* action-editor (8x8, 4x16, or 2x32, depending on how many beats a loop currently has)
* fake-keyboard
* fake-knobs

These four will be placed in separate mode sets.

Additionally, buttons A-H would fit nicely into modifier-buttons category, allowing for holding desired function with right hand, and applying it to desired channels using left hand.

Buttons 1-8 may hold some permanent functions, like arrow keys, maybe transport, and of course, mode set selector. 


## Modes' functionalities

The point of modes is to let Giada developers define a common code for many controllers, providing consistent experience on many devices and easier integration of new controllers.
Thus, many (if not all) modes shall contain their own behaviors, handled by _midiController_ module.

 
### Generic

Messages are passed as-is with no extra logic behind them. These buttons or knobs can be used for whatever the user likes. This mode is assumed for messages that are not a part of any other mode.

### keyboard, fake-keyboard

Keyboard mode should be a default input for any newly created MIDI channel in Giada. If more is present in the system, all should be a selectable input options (along with "generic" controllers without giadamaps).

fake-keyboard needs translation on-the-fly into NoteOnOff MIDI messages (this is what actually defines **fake**-keyboard). Messages would be sent back to Dispatcher, disguised as values that actually came out from a said controller (with original sender ID).

Fake-keyboard shoud emit light feedback to give some clues about which button is which, with a possibility to highlight those that fit to song's key. To a less experienced musician, it will be a very convenient way to improvise something that won't be painful to the audience - even easier than a traditional keyboard.

Fake-keyboard may also define buttons or knobs typically found in physical keyboards:

* Sustain
* Mod (knob or button)
* Pitch up
* Pitch down (knob or button, like in Korg nanoKey)
* Octave up
* Octave down (Should be remembered per Giada channel)

Finally, channel-grid can provide a temporary routing functionality - by selecting channels, a user might choose which Instrument (Sample / MIDI channel) they want to play now, even though still using a single controller. Some keyboards do provide an easy way to switch between MIDI channels, but that's not even close to convenience of selecting actual channels in Giada instead. 

### Knobs, sliders, fake-sliders

A user may want to assign parameters to some knobs or sliders and use them on a currently selected channel(s), rather than just one channel. This also applies to VSTs associated with a channel.

This behavior could be overridden by fixing a specific controller to a specific parameter. Knobs that are a part of "generic" mode are never a subject of these functionalities.

Sliders for now should behave like knobs (no idea why would we make them behave any different).

A clever logic behind the knobs is necessary, since knobs rarely accept a feedback message that sets them to the current parameter state (Although some do, fake sliders surely will!). If one is about to change a parameter that is already set to 100 (in 0-127 scale), and knob sits at 20, it is undesired to suddently jump down to 20 once a knob is operated. Instead, I see this solution as a good compromise:

* To apply no action until knob passes the current parameter position (if turned towards the current parameter position)
* To assume "interpolation" of remaining knob range and apply relative change to a parameter (if turned in the opposite direction)

If a user, in an example given above, turns his knob from 20 to position 18 (they tend to skip values sometimes), the resulting parameter value would be:

18/20 * 100 = 90

Again:

15/18 * 90 = 75

And so on.

This behavior should be governed and translated by midiController, and a converted value passed back to the Dispatcher.

### Transport

If any buttons are defined as a part of Transport mode, they obviously should be bound to appropriate transport control buttons in GUI, automatically and permanently.

A translation feature should be available, if transport buttons in a selected device don't send actual MIDI transport messages.

### Arrows

Arrows can be used for many purposes, and coming up with new ways of using them is welcomed.

* Scrolling through a channel grid
* scrolling though an action-editor
* ..?

### Channel-grid

This is precisely what the grid controllers are for. 

The standard functionality would involve:

* Starting and stopping channels on button push (button release does nothing)
* Automatic binding management (optional)
* kick-ass light feedback (even if bound manually)
 
Light feedback (example of 3-color buttons with two color intensities, guess why..):
* Playing - solid green
* Stopped - dimmed red
* Starting (Queued for playing) - blinking green
* Stopping (Queued for stopping) - blinking red
* Inaudible (sample / note currently not playing due to applied actions) - dimmed green
* Muted - dimmed orange
* External input - orange blink?
* Armed and playing - ?
* Armed and stopped - ?

Blinking must be handled by software - sure, some controllers have their own "blinking" functionality, but are unaware of tempo, which simply looks bad.

Moreover, channel-grid definition should also cover modifier buttons. 

Modifier buttons will always operate in pairs with some other buttons. They are meant to work like "Ctrl" or "Alt" keys on computer keyboard - modifying the meaning of other buttons. Pressing a channel button while holding a modifier button would apply other actions than playing or stopping:

* Select (upon pushing, all currently selected channels should be deselected)
* Mute
* Solo
* Arm Recording
* Kill (Stop immediately)
* Create Sample Channel here (Only on empty spaces)
* Create MIDI channel here
* Delete Channel
* Reset channel (move channel's playhead to the beginning)
* Pause (currently not applicable)


### Action Editor

Obviusly I mean a Sample Channel(s) action editor by this.

If we take a closer look at currently available sample editor, it is pretty much a way of describing drum patterns, one instrument at a time. The most usual scenario is placing Note messages on 8th or 16th intervals, depending on loop length and others.

This is where - yet again! - 8x2 or bigger matrix of buttons comes into play - it is well suited to show and modify actions on a channel.

Personally I also own a controller with 2 rows of 16 buttons - it screams "action editor" right away.

But on far more popular Launchpads, a typical action controller with 16 steps, can be split into two rows of 8, why not. With so many buttons available, controlling up to 4 sample channels may be possible (this is where an order in which channels were selected matters). 

Some compatibility with messages out of visible grid could be achieved with clever color manipulation, but I think this is an obscure case and out of the scope of this work. For now, let's just say that if there are any notes off the grid, they will be presented on the closest button, and not modified in any way, unless erased and placed again. 

Features:
* Color indication of KeyPress, KeyRelease and Kill messages
* Light indication of current loop position (Even if channels are not playing)
* Different colors for channels that are stopped or muted, possibly somehow compatible with channel-grid color palette
* Normal button press will either place KeyPress or remove it
* Two modifier buttons for placing KeyRelease and Kill (not that frequently used, I think)
* Arrows left/right (or dedicated buttons) may zoom in or out the timeline (from 8th to 64th fraction of beat?), at the cost of how many channels are displayed simultaneously
* Arrows up/down (or special buttons) scroll through the action editor, if more channels were selected than the matrix can present.