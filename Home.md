# Welcome the Wiki where I showcase some of the scripts I developed while learning to code for [Bot of Legends](http://botoflegends.com), which at the time from when I joined the forums in Nov 2012, was the biggest and well known Scripting platform for the the game [League of Legends](https://en.wikipedia.org/wiki/League_of_Legends), which had 27 million active players a day.

Starting out I had no knowledge whatsoever of what scripting meant, and wrote my first piece of code in a notepad text file.
 [The first working piece of code I wrote was an amazing 25 line script](https://pastebin.com/Djcg5vKd) which drew a circle around my character that could be toggled off and on, and a toggle-able option to instantly kill enemies if you had enough damage to execute them.

![](https://i.imgur.com/y4cjO0o.jpg)

## First time working with Arrays
One of the first projects I had decided would be an amazing tool, although I had extremely limited script knowledge at the time was tracking which enemy characters were unable to move, and then checking if your character had some form of crowd control to keep the enemy locked down and unable to move for even longer.
The script was terribly optimized but from the trials I gave it, it worked EXTREMELY well
Getting 20+ kills both games I tried it out on.
I had to list all abilities that had a form of crowd control, list the projectiles speed, delay, range, width, if it would stop when hitting a minion, and if it was a skill shot or targeted ability.

![](https://puu.sh/75hgH/8873ac11c5.jpg)

![](https://puu.sh/74jz0/856af590ef.jpg)

[Script Link](https://github.com/bolsilent/BoLScripts/blob/master/ccChainer.lua)


## Silent Brand
![](https://i.imgur.com/Rv94Kvj.png)

Silent Brand was a script I spent a decent amount of time on which Included a bunch of features such as 
* Smart Harass(attacking an enemy by using minions even if the enemy themselves is out of range)
* Using your AoE abilities on as many enemies as possible for the best possible damage output
* Gave tips on how to win your match up in the menu of the script(Taken from professional players games)
* [Showed exactly how much damage your abilities would do over the enemies healthbar](https://gfycat.com/FlashyWastefulAllensbigearedbat)
* [Smart "safety net" to keep enemies from getting close than you want](https://gfycat.com/ThirdSparseAtlanticsharpnosepuffer)
* Auto Interrupting channeled spells from  enemies
* Smart Ult which accounted for how much damage could be done to the enemy including using minions and enemy teammates to insure the most amount of damage was done. 


## Fully Automated Gameplay
The biggest and most rewarding(and frustrating) project I ever worked on was a script that was written with the main purpose being that you didn't have to play the game at all.
It could be considered an AI I suppose, as It supported

* Attacking with every one of the 127 characters and all of their abilities
* Walking around and following your teammates as a real player would
* Intelligently run back to safety if hit by an enemy tower
* Account for collision when casting abilities to assure the highest chance of hitting the enemies
* Using Items and spells to heal your team mates so insure they didn't die
* Buying Items

[Example of the script in action](https://giant.gfycat.com/CaringDarkDiscus.gif)

