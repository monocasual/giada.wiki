# midiController in greater detail

I dream of Giada being a piece of software regarded in the community for many reasons that already make it unique, but also for a unique, flexible control scheme using simple MIDI conterolles.

My vision is to gradually build up a library of controllers specifications, vastly exapnding capabilities of current giadamaps. This way, the userbase will surely grow, having an out-of-a-box experience on hands, and a unique (hopefully good!) control scheme.

It is pretty much impossible to cover all possible midi controllers, including pieces that do not exist yet. However, there are some trends in building such devices, that allow us to generalize their capabilities into a bunch of _modes_.

# Modes

Modes are a set of predefined subgroups of controls offered by a device. Each device must have at least one mode, or many modes.

Modes also will contain information about possible feedback messages to the controller. Knobs and sliders rarely will need any - but most buttons these days do have backlight in controllable color. 

Each mode may contain additional parameters, like sample grid size.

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
* **fake-knobs** - a button matrix (I think only 8x8 makes sense here), that can act as 8 faders, each with 8 values
* **modifier-buttons** - A few buttons that can be used for applying specific actions on channels, like "arm" or "solo"
* **mode-set** - if a device have a few mode sets specified in giadamap, a button (or a few) is necessary to switch/cycle between them. These must be permanent.

### Example: AKAI APCkey 25

(honestly I picked one at random, I don't know anything about this device)

![](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2F6be54c364949b623a3c0-4409a68c214f3a9eeca8d0265e9266c0.r0.cf2.rackcdn.com%2F991%2Fimages%2FAPCKey25_ortho_web_lg.png&f=1&nofb=1)

Clearly this controller has a few modes that can be defined:
* keyboard
* knobs (and with knob ctrl buttons present, I assume there will be much more knobs in giadamap than just 8)
* transport, or at least partially covered
* arrows
* modifier-buttons (the "soft keys" portion, unless device somehow handles them itself)
* channel-grid
* action-editor

In this case there is no need for fake knobs or keyboard, because the real ones are obviously here, although could be easily implemented as well.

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

Additionally, buttons A-H would fit nicely into modifier-buttons category, allowing for holding desired function with right hand, and applying it to desired channels using left hand. That would of course apply to the same mode set as channel-grid.

Buttons 1-8 should hold some permanent functions, like arrow keys, maybe transport, and of course, mode set selector. 


