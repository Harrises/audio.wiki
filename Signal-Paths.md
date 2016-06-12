# Signal Paths
This is my attempt to describe what I'll call "routing". Basically, this is an attempt to describe the analog and digital signal paths.

## Terms

### X32 Console
This is the sound board

### AES50
These are digital snakes. There are two of these behind the drums, I'm referring to them as "top" and "bottom"

### Physical Routing
Within the X32 configuration, some pages deal with "physical" routing.

### Logical Routing
Within the X32 configuration, some pages deal with "logical" routing. These can then be routed to "physical" devices.



## X32 Console Routing
Here's the way that the "routing" configuration on the board is configured. To see this config, press the "ROUTING" button to the right of the screen. This opens up a screen with the following pages:

### Home
![Routing Screen 01](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_01.jpg)

This screen is called "home", but what it's really doing is configuring **physical inputs**.

The first 4 columns control the inputs that feed the main 32 channels on the board. These should be configured as shown in the image as "AES50 Axx-xx" with the numbers that correspond to each of the column labels. This maps inputs 1-16 on the bottom AES50 to channels 1-16 on the board, and inputs 1-16 on the top AES50.

These should never change, unless you want to do playback from a laptop or something like that


### Out 1-16 (page 2)
![Routing Screen 02](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_02.jpg)

This is a little weird because this does not actually configure any physical outputs, this is a "logical" mapping. What this means is that this page doesn't control where these outputs go, that happens on other screens.

What this screen does is control what signal will go to the main 16 logical outputs that the system supports. This will probably make more sense as you read through the rest of the screens.

In order to configure this screen, you have to use the left-knob to select each output and then select the signal to map to that output.

Here's a list of our current mappings:

01: Mixbus 01 "Pre-Service" (tap: Post-Fader)
02: Mixbus 02 "Worship" (tap: Post-Fader)
03: Mixbus 03 "Speaker" (tap: Post-Fader)
04: DirOut Ch 08 "Click" (tap: Pre-Fader)
05: DirOut Ch 28 "Ambient" (tap: Pre-Fader)
06: DirOut Ch 10 "Electric 1" (tap: IN/LC)
07: DirOut Ch 11 "EG2" (tap: IN/LC)
08: DirOut Ch 09 "Bass" (tap: IN/LC)
09: DirOut Ch 15 "Keys Left" (tap: IN/LC)
10: DirOut Ch 16 "Keys Right" (tap: IN/LC)
11: MixBus 09 "PM-Drums-L" (tap: Post-Fader)
12: MixBus 10 "PM-Drums-R" (tap: Post-Fader)
13: MixBus 13 "Bonus" (tap: Post-Fader)
14: MixBus 12 "PM-Vocals-3+" (tap: Post-Fader)
15: Main L (tap: Post-Fader)
16: Main R (tap: Post-Fader)

### Aux Out (page 3)
![Routing Screen 03](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_03.jpg)

This page is a little weird because it is both **virtual** and **physical**. The Aux outs are **always** routed to the physical outputs on the back of the X32 Console.

There are 6 AUX outputs that are currently configured as follows:

These mappings are currently set to:
1: (not used)
2: DirOut Ch 01 "Kick" (tap: Pre-Fader)
3: DirOut Ch 25 "Marli Vox" (tap: Pre-Fader)
4: DirOut Ch 26 "Vox 2" (tap: Pre-Fader)
5: DirOut Ch 12 "Marli's Guitar" (tap: PreEQ)
6: DirOut Ch 13 "Acoustic 2" (tap: PreEQ)

### P16 Out (page 4)
![Routing Screen 04](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_04.jpg)

This page is similar to pages 2 and 3, but it controls a set of outputs called "P16 Outputs". For our purposes, there's nothing really special about these outputs compared to any of the other outputs.

This configuration has gotten kinda messed up currently. I'll updated this as we get this ironed out.

### AES50-A (page 6)
![Routing Screen 06](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_06.jpg)

This page (and pages 7 and 8) control **physical** routing. This is where we map the outputs defined on pages 2, 3, and 4 to actual physical outputs.

This page specifically controls mapping logical outputs to the XLR outputs on the digital snakes. Column 1 is for outputs `AES50A 1-8`, which are the 8 XLR outputs on the **bottom** AES50. Column 2 is for outputs `AES50A 9-16` which are XLR outputs 1-8 on the **top** AES50.

Currently, these are mapped to `Out 1-8` and `Out 9-16`, which means that the outputs on page 2 will be mapped to the 16 XLR outputs on the digital snakes.


### AES50-B (page 7)
With our configuration, this page doesn't actually do anything (we don't have anything connected to AES50-B, both digital snakes are on the "A" channel).

### XLR Out (page 8)
![Routing Screen 08](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_08.jpg)

This is another **physical routing** page. This controls which outputs are sent out the XLR outputs of the X32 Sound Board itself.

These are currently configured the same as the AES50 outputs -- they route the outputs configured on page 2 to XLR outputs 1-16 on the back of the board.


## Physical Routing

### AES50 (Digital Snakes)
As far as inputs, inputs 1-16 on each snake are the channel inputs for the X32. The bottom snake is 1-16 and the top is 17-32.

Right now, outputs 7 and 8 on the top digital snake go to the left and right fill speakers. Other than that, no other outputs are connected back there.

### X32 Console XLR and Aux Outs

As far as inputs, the Aux ins are connected to the Mac and the Airport Express (for air play).

As far as outputs, there are 6 AUX outs and 16 XLR outs.

The configuration for these is on the "XLR Out" and "AUX Out" pages. Here's what's physically connected there:

**AUX outs** are connected to individual 1/4" cables that run under the desk either to the in-ear monitor "brain" called "IM-16" or to the small mixer below the desk.

**XLR channels 1-14** are connected to a small snake that runs under the desk. Each channel on the snake is connected to the same number on the snake. So on the back of the board, 1 goes to 1, 2 goes to 2, etc. This snake also runs down to the in-ear monitor brain, except for channels 1-3 which go to the small mixer that sends to the lobby, green room, and nursing-mom's room. 

Unfortunately, the numbering on the back of the IM-16 does not match the numbering on the snake. Maybe we'll re-do that at some point. Right now, you can go to the routing page in the X32 and look at the "Out 1-16" page and get a feel for where things are going by seeing which logical outputs are routed to each channel.

**XLR channels 15-16** are the main L-R that go to the amp closet.


## The mess under the desk:
Okay, this is where it gets weird.

X32 Outs 1-3 (which are assigned to mixbus 1-3) go to channels 1-3 on the small mixer. This mixer has two outputs. One output goes to the camera, and the other goes to the headphone-amp.  The headphone-amp sends a feed to the green room and another feed to the amp on the top shelf which feeds the lobby.

![](https://raw.githubusercontent.com/Harrises/audio/master/photos/monitors_01.jpg)
![](https://raw.githubusercontent.com/Harrises/audio/master/photos/monitors_02.jpg)
![](https://raw.githubusercontent.com/Harrises/audio/master/photos/monitors_03.jpg)
![](https://raw.githubusercontent.com/Harrises/audio/master/photos/monitors_04.jpg)
