![ShellCore Command Remastered Drone Overhaul](https://i.ibb.co/CWw4WD8/droneverhaul.png)

This is a page on my intentions for drones and how they will work in ShellCore Command Remastered.  

# Introduction
If you've played a prototype version of the game before (or if you've been paying attention to the conversations on the Discord server), you'd know the prototype currently only supports mini drones. This is primarily because many of us want a more in-depth system for drones in the remaster than what was present in the original games, and in particular, **customizable drones**. It would indeed be really cool to be able to send custom drones into the battlefield at the press of a few buttons, so we decided we were going to try implementing drone customization into the game. This did mean that spawning abilities were neglected for a while since planning out how customization was going to work would need some brain power, which we needed to spend on other things like implementing all the features currently in the prototype (Take a shot every time I use the word "implement" in this document).  

Currently though, there aren't many big things left from the original games to implement. Tasks are currently being worked on by Ormanus, which leaves only the Core Upgrader and upgrade shards. Now, I am fully aware that having to collect shards alone and without the assistance of several worker drones would be a very sad thing indeed, which makes implementing drones the obvious task in hand. This is exciting territory since this will be the first real concept that would be completely original to the remaster, instead of just being ported over from the original games (other than the sector creator but that's a whole other conversation).

# My ideas
Out of the features in the current prototype, the Ship Builder is particularly important to this task since it can be expanded to support not just ShellCores, but drones as well. Drones would use the same kind of parts as normal ShellCores, so it is particularly helpful to have a nearly complete system for such a purpose.  

However, there will certainly have to be rules behind how many and what kind of parts you can place on drones. We also don't want drones to be completely unlike their original counterparts, rather we should be inspired by the original drones' designs and build on them. Ignoring the combat, gun, and bomber drones, there are eight different drone types in the original games, so I think there should be eight different _frameworks_ for drones in the remaster, which you can add parts into for customization.  

Now, how would that work? My idea is to have each drone-spawning part contain an individual **drone blueprint**, which you can then expand on. All drone-spawning part collected in the game would contain a blueprint containing one of these eight frameworks, which you will then be able to edit yourself. I think this idea is versatile since it allows the original drones to still exist in their raw concepts, though your own drones may not look anything like them.

From here, there are two questions that come to mind- What in particular would differentiate these frameworks and make them hold their original drones' concepts in spirit, and how we are going to be able to edit these blueprints to create original designs. They will each need their own sections so have fun reading it all.

# Drone blueprints and cores
