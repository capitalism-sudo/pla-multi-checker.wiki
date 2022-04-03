# Getting Started

# What you'll need

You'll need the following:

1. A switch with Nintendo Switch Online
2. Access to Discord
3. A computer and the EtumrepMMO/Alpha applications downloaded
4. A Web Browser

# How to Dump Pokemon

You'll need to reach out to a sysbot on Discord. There's one in my discord, but there's also others out there. You specifically want one that's offering Pokemon Dumps. When you get to a server with one, find the correct channel and type "$dump" (without the quotes) to be put in the queue. From there, it will PM you a trade code. Connect with the trainer, and hover over each pokemon you want to dump. No need to actually trade. When done hovering over, quick out of the trade and the bot will PM you the dump files. Reset your game and you're good to get your seed!

# Using the Seed Checker Tool

## Checking an MMO seed

When you first load the page, this is what you see:

![seedcheckerparts](https://user-images.githubusercontent.com/72461242/161102232-58bd1b51-99f9-4646-90e9-61904847e3c4.png)

Here are what the various sections mean:

1) Seed input - Paste (or type) the seed you received into this box.
2) Shiny Rolls - Select whatever level of research you have in this box. Shiny Charm includes level 10 research, as you can't have the charm without having level 10 in all.
3) First Round Spawns - The number of spawns are 4 (the initial group) + the number of respawns. So, if you go to an MMO and capture 5 pokemon, then on the 6th one there are no respawns, that means there are 4 + 5 = 9 first round spawns. If this is incorrect, the paths shown might not be valid.
4) Bonus Round Checkbox - Check this if there is a bonus round after the first round is finished.
5) Bonus Round Spawns - Same as first round spawns, but there are only 2 options. Generally, it's safe to set this to 6.
6) First Round Pokemon - Select the species of the first round.
7) Bonus Round Pokemon - This is auto populated from the first round pokemon you get, select what shows up in the bonus round. It will either be an evolved form, or an all alpha form.
8) Filters - These can be selected at any time after checking the seed, so you can filter out whatever you want.
* Shiny or Alpha - This will display either shiny or alpha.
* Shiny Only - Will display only shiny results. Can be used with the Alpha Only filter 
to show Shiny Alphas.
* Alpha Only - Will display only alpha results. Can be used with the Shiny Only filter to show Shiny Alphas.
* Show Default Paths Only - When checked, this will only display results that do not involve multibattling. This is useful for pokemon that run away, as they cannot normally be multi battled. This can be used with Shiny Only and/or Alpha Only filters.
9) Check MMO Seed - Click this when you're ready and it will get all of the paths for you.
10) Results window - Results are displayed here.

### Reading Your Results

![results](https://user-images.githubusercontent.com/72461242/161104590-cc690755-3bd8-4319-8cee-363b94585615.png)

This is what a typical results panel looks like. Here is how you can read the information.

1) Sprite - This shows the species sprite. It will also display the shiny or normal sprite, depending on if this result is shiny or not.
2) Species - This is the pokemon species. If there is a '-' in the name, that usually indicates form. For the most part, this is the Hisuian form of a pokemon, but in the case of Unown it is the letter of the alphabet it represents.
3) Shiny or Alpha status - This shows whether the pokemon is Shiny or Not Shiny, as well as Alpha or Not Alpha. In this case, the pokemon is both Shiny and an Alpha.
4) Path - This is the path you will follow to reach this target. See below for how paths work.
5) Pokemon information - Information about the pokemon, such as gender, nature and IVs. IVs are hidden in PLA, but still exist.

## Using the Spawn Checker Tool

Here is what you see when you load it up:

![image](https://user-images.githubusercontent.com/72461242/161406951-1eedde41-a310-4222-8c71-cdca6069ba37.png)

1) Input the seed you received from the etumrepAlpha tool here.
2) Set the level of research you have. Remember, Shiny Charm includes level 10 research.
3) These are various options for checking:
* Static Alpha? - If the pokemon is a static alpha spawn, check this box. This will make sure it includes the 3 guaranteed perfect IVs in the calculations.
* Spawn is Fixed Gender/Genderless? - If the pokemon has a fixed gender or is genderless, check this box. Otherwise, the natures may not be correct.
4) Gender Ratio - This can be set after searching. It will change the Gender display on the results pane to reflect the proper ratio, so you know what the gender of the target will be.
5) Click this button when all options are set and seed is inputted to begin calculation.
6) This is the results area.

### Reading Your Results

The results pane will display a number of advances to the next shiny. For normal spawns, advancing time once will cause it to respawn. For static alphas,  you will need to advance 3 times in order to make it respawn. After you catch/kill/make it run, then camp again to advance time. Each time you do this is one advance.

# How to Path

A path is how you reach your given target. There are generally two paths:

First Round - How you path to get the proper bonus round
Bonus Round - How you path to reach the target.

Note: Not all pokemon targets need a bonus round. The following is an example of a first round pokemon:

![image](https://user-images.githubusercontent.com/72461242/161105517-1d04dba7-4804-4d0a-ad3a-7b30f9fa8173.png)

However, for bonus round pokemon, there are several potential paths to follow:
* First Round Path
* Revisits
* Bonus Round Path


## First Round Path

A first round path is represented by numbers inside of brackets. This is how many pokemon you will despawn at one time for each "step" of the path.

![image](https://user-images.githubusercontent.com/72461242/161105775-d04179cd-fb32-454f-bf6a-b4360992d399.png)

For this first round, your path is 1, 2, 3. That means despawn 1 pokemon at once, 2 pokemon at once, then 3 pokemon at once.

### How to despawn multiple pokemon at once

The only method to do so is by getting into a battle with multiple pokemon. A pokemon will despawn if you defeat it in battle, catch it, or it runs away. If your path says, for instance, 1, you can either catch or defeat it. If it says 2, you will need to get into a battle of at least 2v1, and defeat/catch 2 pokemon. If you end up in a battle with more than 2, you need to run after defeating 2, otherwise your path will be off.

## Revisits

Revisits are done by first following the first round path, then despawning pokemon until that number of pokemon are left on the field. Then, return to camp and then back to the MMO. You need to get at least 100y away from the spawns in order to trigger properly. In the example above, it says Revisit [3], which means that after you complete the first round path of [1,2,3], you would despawn pokemon until there are 3 left, then return to camp and back to the spawn. Note that sometimes a path will require multiple revisits. A revisit of [3,1] would require you to revisit with 3 left, catch 2, then revisit while there is only 1 pokemon left.

## Bonus Round Path

This functions exactly like the first round path. If a pokemon is listed as Init Spawn, like in the example above, it will show up when the horde appears. Otherwise, you will need to despawn pokemon in the bonus path to reach your target.
