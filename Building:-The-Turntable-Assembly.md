# Turntable Assembly

The turntable is what separates the IIDX/BMS from other rhythm games. In my opinion, it is one of the defining aspects of this type of rhythm games. While providing for a fun and new way to play, it also forces the player to learn more elaborate techniques than normal key-based rhythm games. That's why it's important to get the turntable feel right, so the playing is as fun as possible. In this part of the guide, I'll focus completely on the physical and mechanical part of the turntable assembly.

## Turntable design
For this controller, I opted for a regular rotary encoder instead of the more common, shaft with gear and quadrature light sensor design as seen on commercial controllers. There are a few reasons for this:

- The rotary encoder provides us with a shaft that can be built upon, so I don't need to design one with bearings etc. myself. This is the most important reason.
- The rotary encoder provides us with more than enough accuracy for the turntable. In fact, I'm fairly sure we can have up to 2-4X the accuracy of a DJ DAO.
- We don't have to worry about aligning light sensors or anything.

However, there are a few problems with this design:

- It's rather tedious to get the turntable to not be too hard to turn or too light to turn. Since the height adjustments are made through raising the turntable axial hub (seen in the diagram), you have to take the turntable disc away every time you adjust it. A fix for this could be to make the felt part that touches the turntable disc smaller, resulting in a smaller overall friction, making it easier to have the turntable not bee too stiff. However, this would need the turntable touch something else than felt on the parts where it's not touching felt, e.g. bearings, which would make the design even more complex.
A fix for this could be to add some sort of spacer between the turntable axial hub and the turntable disc, and first making a rough fit with the axial hub and then fine-tuning with the spacers.
- To change the background image below the turntable, you'll have to disassemble it completely. A change in the design, where the assembly was only attached to the frame with the 4 outer screws would alleviate this, but then it isn't as rigid.

### Explaining the design

The turntable is the most involved piece in this controller, and that's why you should really understand how it's designed before you begin building it. Let's look at this diagram:
![](https://github.com/Lipastomies/BMS-ASC/blob/master/wiki_resources/diagrams/turntable/side_diagram.png)     
_A side view of the turntable mechanism._

The turntable consists of 
- A turntable disc that the player rotates
- A shaft that connects to this disc by a mounting hub
- An encoder that detects the turning and sends signals to the arduino board. Connected to the shaft with a flexible coupler
- Supporting bearing that takes the brunt of the lateral forces that are directed to the turntable
- The turntable housing, a slanted piece of MDF that gives the turntable its shape and raises it to arcade height
- Acrylic pieces, machine screws and nuts for fastening everything together.
- The frame that supports it all, made beforehand.

The reason I chose to make the turntable like this is that it's quite easy to build, and the bearing should protect the encoder from forces. Another, easier way would be to just connect the mounting hub directly to the encoder. This is also possible, and might be preferable for those that want to cut on the manufacturing time and costs without much impact in the controller function.

## The design piece by piece

The pictures that you'll see here are FOR ILLUSTRATION ONLY; Use the vector drawings in .svg form found in the project plans when you'll laser cut/print references.

### Encoder
The encoder is the part that actually registers the rotation of the turntable disc and sends it to the Arduino. We mount the encoder by using M3 screws that fit in holes in the encoder. It's important to get the encoder and the turntable disc straight so that the disc can turn freely. The mounting plate itself is a simple piece of 5mm acrylic (or your choice of material), that has holes for the M4 screws that go through the whole turntable construction as well as the M3 screwholes that keep the encoder in place. It also has a 20mm hole in the middle, since the encoder has a lip that goes in that. Make sure that your encoder fits the plate design illustrated here (fastening holes on a 30mm diameter circle, 20mm diameter lip). 

![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/turntable_encoder_fastener.png) 

_The encoder fastener plate. The holes in the center are for the encoder._

### Dowel, bearing & mounting hub
The dowel is connected to the encoder's shaft with a flexible coupler. This gives us a little leeway in the movement of the shaft, which is good since then the disc can move sligthly without it affecting the encoder or putting strain on it.
### Bearing housing
The bearing is held in place with acrylic plates that can be seen surrounding the bearing in the side view diagram, as well as the acrylic ring. These plates are made of 3mm acrylic sheet. They have holes for the bearing as well as holes for M4 screws to hold the plates in place.
![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/bearing%20fastening.png)

_The different bearing fastener plates. Note that the left plate has a smaller diameter hole that makes it act like a stopper for the bearing._

### Acrylic plate & acrylic ring

The acrylic plate is very much the same as the one you can see in the controller's arcade counterpart: A piece of clear acrylic that holds the turntable assembly. It's made from 5mm acrylic.

![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/top_plate_turntable.png)

_The turntable acrylic plate. Note the 4 screwholes that align with the inner screwholes in the turntable frame. We'll be using these to hold the turntable assembly in place, as well as the outer 4 screwholes._

The acrylic ring is a disc of 5mm acrylic that's between the acrylic plate and the turntable housing. In an ideal world, it would have a slanted outer edge and it would be lighted, but for this controller I didn't bother to do this.

The acrylic ring also acts as the mounting point for the bearing and its supports, which is why it has 4 additional screwholes when compared to the acrylic plate.

![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/turntable_acrylic_light_diffuser.png)

_The acrylic ring. Note how it has 4 machine screwholes in it to keep the bearing supports in place._

### Turntable housing
The turntable housing is the part that houses the spinning turtable disc, and it's important that you get the housing right. In these plans, the housing is made from 3 layers of MDF: A rim of 10mm MDF that we'll route a rounded outer wedge to for aesthetics and so that our scratch hand does not hurt from us accidentally hitting it, a 6mm MDF bottom plate that's the same circumference as the 10mm rim but that is directly under it, and a 6mm inner piece that fits inside the 10mm rim so that our turntable disc isn't too low.

![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/turntable_mdf_10mm.png)

_The 10mm outer rim for the turntable housing. Black color means that the MDF is cut there, whereas red is only for indicating the center of the disc, as well as showing how deep the rounded edge goes. As you can see, the actual piece is almost completely air and is really flimsy before it's glued to the bottom disc._

![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/turntable_mdf_lower_piece.png)

_The bottom disc for the turntable housing. Same color coding as for the outer rim. The red ring here shows the inner wall of the outer rim, so you can place it correctly. Notice the four machine screw holes in the disc that attach the turntable housing to the rest of the controller. Also notice the 50mm hole in the middle of the disc, through which we'll take the turntable shaft and bearings, etc._

![](https://github.com/Lipastomies/BMS-ASC/blob/master/plans/png/turntable%20assembly/turntable_mdf_inner_filler.png)

_The 6mm piece that goes inside the 10mm rim. Note that the holes for the screws are big enough to have the machine screws sinked in them, as seen in the side diagram of the turntable assembly. Also note that the 50mm center hole is also present here._

And here's a picture that perhaps explains the design a bit better. It has all of the pieces glued together.
![](https://github.com/Lipastomies/BMS-ASC/blob/master/wiki_resources/build_imgs/turntable_mdf_with_inner_filler_piece.jpg)
_The complete housing before surface treatment._

## Building the Turntable Assembly

### Needed tools

Laser cutter
Router

### Needed materials

### Turntable Housing
First, cut the different pieces needed (10mm rim, 6mm thick bottom plate, 6mm thick inner plate) according to the plans.
After you've cut the different parts (10mm thick rim, 6mm thick bottom plate, 6mm thick inner plate) it's time to join them together. When joining the rim and the bottom plate, you'll have to extra careful to get the rim exactly centered on the bottom plate. Otherwise you'll have problems with the turntable disc spinning, and you might have to make the disc a smaller diameter than what you planned, OR you might have to file away some material from the rim, which is quite difficult. After the glue has dried, you should sand the piece to get rid of the inevitable slight misalignments between the rim and the bottom to make it seem like one continuous piece of wood.

![](https://github.com/Lipastomies/BMS-ASC/blob/master/wiki_resources/build_imgs/turntable_mdf_with_bottom_plate.jpg)

_The rim and the bottom plate glued together. As you can see, the rim is really thin, and can not take a beating without it being glued to the bottom plate._

After joining the bottom plate and the rim, it's time to glue the inner piece to the inside of the turntable. Here it's important to align the holes in both plates with holes. You can still drill/chisel/file them more open after this, but it's better to get things right in the gluing phase.

![](https://github.com/Lipastomies/BMS-ASC/blob/master/wiki_resources/build_imgs/turntable_mdf_with_inner_filler_piece.jpg)
_The turntable housing with the inner 6mm piece glued on._   


After you have fully assembled the turntable housing, it's time to surface treat and paint it. Follow the same procedures as in when making the frame, shown [here](https://github.com/Lipastomies/BMS-ASC/wiki/Building:-The-Frame#surface-treatment).