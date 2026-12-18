# FAQ

## Where is the Pizza Tower Client?
It should be under the "Client" tab of your Archipelago Launcher. If you've just installed pizza_tower.apworld, you'll need to restart the Archipelago Launcher in order for it to show up (this is good practice after installing any other apworlds as well).

## I have the Pizza Tower Client open, but I still can't join the Multiworld!
Make sure both your apworld and game mod are up-to-date (current version is v4.0.1). Also, make sure you're using the Pizza Tower Client, *not* the generic Text Client. (It's the one with Peppino's head next to it.)

## How much harder is Expert logic?
In Expert logic, you're expected to: 
- Do advanced movement techniques, like high jumps, mach launches, and crusher flying
- Use enemies to improve your mobility
- S-rank some levels without Lap 2
- Pull off some precise and unintuitive platforming, sometimes under a time limit
- Exploit obscure knowledge to get some checks early

Essentially, Expert logic is made for players who are familiar with Pizza Tower speedrunning, or otherwise have some background in high-level play. [The Pizza Tower Speedrunning Wiki](https://pizzatowerspeedrunning.wiki.gg/) is a great resource for learning advanced gameplay.

## How do I kill Hamkuffs as Gustavo without my Spin Attack?
Mach dash

## Will you add more checks?
The short answer is that we have no plans to add more checks right now.

The long answer is that we would prefer to start adding new checks once we overhaul the entirety of the game's access logic. Right now, each check takes into account every move that could possibly be used to reach it from the beginning *of the level*. This usually results in extremely long access rules that are very tedious to discover and write. The overhaul will be intended to take advantage of Archipelago's Regions system a lot better, as well as try out the new Rule Builder system introduced in 0.6.7. Once that's done, access rules will (hopefully) be much easier to write, only taking into account the moves needed to reach the item from the beginning *of the room*. The problem here is that completely rewriting our logic system is a very, very long and boring process, so until we decide the rewrite must be done, we will most likely not add more checks.

## Can you add Lap 3, my favorite reskin, hard mode, or some other modded/unused content?
Our philosophy for this implementation is to keep things consistent with what a casual player might expect from the game. In other words, in order to limit confusion, we try to only add things that show up in the vanilla game, or are otherwise easily understandable to someone who hasn't played the game very much. Modded and unused content tends to push that boundary a little too hard, so we generally try to stay away from it; as a result, we haven't gotten any questions asking "What does this do?" yet, and we would prefer to keep it that way. Also:
- Unused content tends to not be very good (it's unused for a reason, after all)
- Using assets from other mods without permission would be really uncool for us to do

As for reskins, even though we have no intention of officially adding any reskin to the mod, you're more than welcome to patch your copy of the mod with your favorite reskin yourself (people have done it before!), but we, the devs, probably won't help you with that (so please don't ask us).

## But Lap 3 is so cool!
I want to elaborate on our stance on Lap 3, since it's something we're asked about *very often*. If the above section didn't convice you, here's some more reasons why we specifically won't add Lap 3:
- It doesn't add much to the experience. Pizzaface chasing you around encourages you to go as fast as you can. But you're playing Pizza Tower... you were already doing that. The only consistently substantial difference between Lap 2 and Lap 3 is that, in the latter, if you go too slow even once, you're kicked out of the level. It's not particularly difficult, if you know what you're doing. It's more Sisyphean than anything.
- Lap 3 would add a lot of end-game checks. These are the kind of checks that we *don't* want more of; if we add more checks, we want them to be ones that can be accessed early, with few or no moves. Lap 3 checks, which would require almost *every* move, are the opposite of what we're looking for and would most likely just have filler items.
- We just plain don't like it. We'd rather work on something else.

## What about Lap 4?
Please stop asking questions.