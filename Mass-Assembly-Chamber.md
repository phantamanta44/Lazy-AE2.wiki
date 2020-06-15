[[https://i.imgur.com/wtlEScQ.png]]

The **Mass Assembly Chamber** is a multi-block apparatus that provides autocrafting for crafting table recipes. It's intended to be an easier means of scaling up autocrafting than traditional molecular assemblers, which consume many channels and require intricate structures to maximize efficiency.

# Assembly

[[https://i.imgur.com/UnIXzKr.png]]

The Mass Assembly Chamber is structured similarly to the classic AE1 molecular assembler. It should be a cuboid with:

* Edges composed of MA Frame.
* Walls composed of MA Vent.
* Exactly one MA Controller in one of the walls.
* Interior composed of MA Crafting Coprocessors, MA Pattern Providers, and air.
* At least one MA Pattern Provider.
* At most 512 blocks of volume.

To finish assembly, right-click the MA Controller. If all is successful, the structure will form and light up blue. The assembler can then be connected to your ME network from the controller.

Note that if you wish to add more pattern providers or coprocessors, you will have to disassemble and reassemble the assembler. This can be done by simply removing any block in the structure, replacing it, then right-clicking the controller again.

# Function

[[https://i.imgur.com/f3P3AUw.png]]

The Mass Assembly Chamber can be right-clicked anywhere to bring up its GUI. From here, you can access the inventories of the pattern providers, which store the patterns available to the assembler. Each pattern provider grants an additional 36 slots of pattern storage space. The search bar at the top of the screen can be used to find existing patterns more easily.

While a crafting operation is in progress, the displays at the bottom-left will show the current recipe as well as various stats about the assembler.