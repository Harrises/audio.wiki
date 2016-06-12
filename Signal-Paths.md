# Signal Paths
This is my attempt to describe what I'll call "routing". Basically, this is an attempt to describe the analog and digital signal paths.

## Terms

### X32
This is the sound board

### AES50
These are digital snakes. There are two of these behind the drums, I'm referring to them as "top" and "bottom"

### Physical Routing
Within the X32 configuration, some pages deal with "physical" routing.

### Logical Routing
Within the X32 configuration, some pages deal with "logical" routing. These can then be routed to "physical" devices.

## Sound Board Routing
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

This page works basically the same as page 2, but instead of configuring the main 16 outputs, this configures what it calls the 6 "aux" outputs. These work basically the same as the main 16 outputs, but they're just called "aux".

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

### AES50-B (page 7)
![Routing Screen 07](https://raw.githubusercontent.com/Harrises/audio/master/photos/screen_routing_07.jpg)

### XLR Out (page 8)
On the back of the board, there are 16 XLR outs. Channels 1-14 are connected to a small snake that runs under the desk. Each channel on the snake is connected to the same number on the snake. So on the back of the board, 1 goes to 1, 2 goes to 2, etc.

