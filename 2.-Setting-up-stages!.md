## Determining map type. 

Before we can begin, we need to look at the map and understand how this plugin works. 
This plugin uses _visclusters and areas_ as the stages.

What is an area? 
An area is the easiest type of stage to set up. An area is basically everywhere inside a level where stuff is connected. What that means in practice is that the stages in a map are completely isolated from each other. We can look at an example.

![bhop_eazy, stages are completely separated in their own boxes](https://i.imgur.com/SRMRR5h.png)

We can see here, that this stage is isolated and would very likely be its own area. If you want to make sure what area you are in, you can type !areainfo or sm_areainfo and it will tell you the current area index. You can compare this number to other stages to see if they are separate or not. 

If your stages are areas, great. The only thing you need to do is call the command **!setareastage x**, where **x** is the desired stage number. The entire area of this stage will now be set to that number. 
To save your stage data to file, type **!savestages**. If you wish to automatically save stuff further, you can toggle auto-save by doing **!autosave.**

### What happens if your stages are all in the same area?
This will make setup a bit harder, but not impossible. Although, its important to note that these maps aren't always suitable for this stage plugin. 
You can select individial visclusters, and set their desired stage number.
To view visclusters, you first need to type !replicatecheats into the console. This will allow you to do **mat_leafvis 1** on your client. 

![visual representation of clusters.](https://i.imgur.com/aan0pIJ.png)

Here is what that looks like. 
Now, you can set that leaf cluster to be a certain stage manually. The command for that is **!setleafstage x**, where x is the desired stage. This is slow and painful, but can be useful for fixing up small mistakes after the accident. 
The quicker way to do this is to enable the _tracking mode._ Tracking means that every cluster you walk into will turn into the stage you have specified. The command for this is **!trackstage x**, and to stop tracking, the command is **!stoptracking**. 

_**NOTE: Auto-saving is not enabled for tracking mode, as it would potentially cause lag!. You must save your progress using !savestages.**_

The next page will be a rundown of all the commands.