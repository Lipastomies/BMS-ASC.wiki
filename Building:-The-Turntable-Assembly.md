# Turntable Assembly

The turntable is what separates the IIDX/BMS from other rhythm games. In my opinion, it is one of the defining aspects of this type of rhythm games. While providing for a fun and new way to play, it also forces the player to learn more elaborate techniques than normal key-based rhythm games. That's why it's important to get the turntable feel right, so the playing is as fun as possible. In this part of the guide, I'll focus completely on the physical and mechanical part of the turntable assembly.

## Turntable design
For this controller, I opted for a regular rotary encoder instead of the more common, shaft with gear and quadrature light sensor design as seen on commercial controllers. There are a few reasons for this:

- The rotary encoder provides us with a shaft that can be built upon, so I don't need to design one with bearings etc. myself. This is the most important reason.
- The rotary encoder provides us with more than enough accuracy for the turntable. In fact, I'm fairly sure we can have up to 2-4X the accuracy of a DJ DAO.
- We don't have to worry about aligning light sensors, or anything.

### Explaining the design

The turntable is the most involved piece in this controller, and that's why you should really understand how it's designed before you begin building it. Let's look at this diagram:
![](https://github.com/Lipastomies/BMS-ASC/blob/master/wiki_resources/diagrams/turntable/side_diagram.png)     
_A side view of the turntable mechanism._

The turntable consists of 
- A turntable disc that the player rotates
- A shaft that connects to this disc by a mounting hub
- An encoder that detects the turning and sends signals to the arduino board. Connected to the shaft with a flexible coupler
- Supporting bearing that takes the brunt of the lateral forces that are directed to the turntable
- The turntable "stand", a slanted piece of MDF that gives the turntable its shape and raises it to arcade height
- Acrylic pieces, machine screws and nuts for fastening everything together.

The reason I chose to make the turntable like this is that it's quite easy to build, and the bearing should protect the encoder from forces. Another, easier way would be to just connect the mounting hub directly to the encoder. This is also possible, and might be preferable for those that want to cut on the manufacturing time and costs without much impact in the controller function.

### The design piece by piece

## Building the Turntable Assembly

### Needed tools

### Needed materials
