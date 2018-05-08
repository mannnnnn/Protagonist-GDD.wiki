**Skills Involved:** PLANNING, ART, CODE

**Predicted Time:** 15 min - 2 hours per spell

***

There are four main steps in creating a spell for Protagonist.

1. [Check feasibility](https://github.com/mannnnnn/protagonist/wiki/Creating-A-New-Spell#1-check-feasibility-planning) **(PLANNING)**

2. [Determine effect](https://github.com/mannnnnn/protagonist/wiki/Creating-A-New-Spell#2-determine-effect) **(PLANNING)**

3. [Create animation sprites](https://github.com/mannnnnn/protagonist/wiki/Creating-A-New-Spell#3-create-animation-sprites) **(ART)**

4. [Create spellbook entry](https://github.com/mannnnnn/protagonist/wiki/Creating-A-New-Spell#4-creating-spellbook-entry) **(ART)**

5. Add to game **(CODE)**
***

### 1. Check feasibility (PLANNING)
When adding a new spell, it is important to go over the constraints in place for adding an additional spell. Make a list beforehand of the following information:

* ALL LETTERS USED:
* ARTEMIS EXCLUSIVE? : 
* ATHENA EXCLUSIVE? : 
* HAES EXCLUSIVE? : 

The **_ALL LETTERS USED_** field should have a list of all the letters required to cast the spell. You will need to check to see if the player has unlocked all these letters, or where along the storyline they will.



The **_EXCLUSIVE_** fields should be denoted with Y/N based on the following: 

ARTEMIS EXCLUSIVE - No nouns used, At least one 'R' in the letters used

ATHENA EXCLUSIVE - No nouns used, At least one 'D' in the letters used

HAES EXCLUSIVE - Nouns used

***

### 2. Determine Effect
Next up, you should decide what this attack is going to actually do. The most common spells deal an increased amount of damage to the opponent, but some have various elemental effects or harmless, fun animations/text. Determine what sort of spell you'd like to make from the following types:

* **Normal Spell:** This spell format consists of the player casting multiple letters which form into a word, and then are thrown at an opponent. This deals damage on a modifier (x1.5, x2.0) and will do the same amount of damage to every type of opponent.

Ex. SAD, CARD

* **Elemental Spell:** The same as the normal spell except it has an elemental tag associated with it. This tag indicates a type for the spell and what it reacts with. These spells typically have an additional effect when thrown at an enemy or object with a corresponding type.

Ex. CAT, ARC, SEAR, SEA

The current elemental types planned as of 5/8/18 are: CAT, ENERGY, WATER, EARTH 

* **Custom Spell:** These spells diviate from the norm in some way, and require custom code. Usually they activate various parts of the UI or have a randomized chance of activating some effect. Some of these spells trigger dialogue, and some have elemental tags.

Ex. TEST, ACE, RAT

***

### 3. Create animation sprites
Once you've laid the groundwork for what the spell is going to be, it's time to create the art. The main part you'll need to make is a pixel animation with around 10 or more frames. The software used to make most of the spells in-game currently is [Piskel](https://www.piskelapp.com/), which is a browser pixel editor. 

For Ranged attacks:
If you want your animation to throwing an object that the player can aim, use a 100x100px canvas. Throwable attack animations show several of the magical letters squishing together into an object that then flies at the enemy. For these animations, there must be a loopable set of frames at the end of the animation. This is so there's a bit of padtime for throwing the object long distances. Also of note, a lot of the animations in this category are spheres. Once you are done with the animation, save a .gif for reference, and store a .png of the frames in the Protagonist Drive

Ex. 
![SEAR frame sheet](https://media.discordapp.net/attachments/326827337758932995/394238432827932682/SEAR_Spell_Glow.png?width=1163&height=1163)

For Melee attacks:
Very similar to ranged attacks, except no looping animation needed for the ending. These attacks will happen on mouse click on the same location as the mouse.

Ex.
![TEAR frame sheet](https://media.discordapp.net/attachments/326827337758932995/394244739680960532/TEAR_Spell_1.png?width=540&height=540)

For AoE attacks:
These attacks affect everything onscreen, and as such are not aimable. The animation will play in the center of the screen regardless of where it is cast, and as such there is no need for loopable frames. AoE attacks should be drawn on a 300x300px canvas.

Ex.
![CAT frame sheet](https://media.discordapp.net/attachments/326827337758932995/394225543178092564/CAT_Attack_1.png?width=1163&height=1163)

Any changes to the recommended canvas size are acceptable and encouraged, just remember to make a note of it for the programmer's sake. Otherwise, these sizes will be assumed. 

***

### 4. Creating Spellbook Entry
Each spell has a corresponding entry in the spellbook giving a brief overview of what it does for the player's sake. These are all hand-drawn, but take very little time. The spellbook entry is a .png file to be overlaid across this template:

![](https://sites.google.com/site/fightyourbrain/_/rsrc/1525801317129/photo-storage/entryTemplate.png)

A small icon for the spell should be drawn in the box, and then the corresponding fields should be filled out with the spell name in English, in magic, and a brief description of what it does. Every entry must be written by hand. The resulting entry should look something like this:

![CAT spell entry](https://sites.google.com/site/fightyourbrain/_/rsrc/1525801312258/photo-storage/catEntry.png)

***

### 4. Add to game

-This process is currently being updated-