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

The Mass Assembly Chamber can be right-clicked anywhere to bring up its GUI. From here, you can access the inventories of the pattern providers, which each store 36 crafting patterns. Each page of slots in the GUI represents one pattern provider; these can be navigated using the navigation buttons in the GUI or by scrolling with the mouse wheel. If the Mass Assembly Chamber is disassembled, the pattern providers will retain their pattern inventories, but you will not be able to access the patterns without either destroying the providers or re-assembling the multiblock.

When a crafting task is requested, the Mass Assembly Chamber will add the task to its internal queue, which can hold up to 64 tasks by default. Each tick, the Mass Assembly Chamber will try to do some work. The amount of work done per tick depends on the number of coprocessors; by default, this is 1 work per tick plus an additional 3 work per installed coprocessor. Note that each installed coprocessor will also increase the amount of energy consumed per work done!

Once the amount of completed work exceeds a threshold -- by default, 16 work -- the Mass Assembly Chamber will dispatch one queued crafting task. If enough work is completed for more than one task, as many tasks as possible will be dispatched simultaneously. This will cause the ingredients to be consumed from the internal ingredient inventory and will push the crafting result to the output buffer, where it will then re-enter the ME storage network.

## Other Notes

* A pattern provider's page does not need to be selected to access it; shift-clicking crafting patterns into the Mass Assembly Chamber GUI will insert them into the first empty space in any pattern provider.
* Because the interface terminal is designed to work with only ME interfaces, the Mass Assembly Chamber's pattern inventory cannot be accessed from an interface terminal.
