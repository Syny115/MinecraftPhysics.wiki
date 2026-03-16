## Stats
* Health
* Boss Health
* Hearts
> basically ammo
* Score
* Time
> We'll probably do away with the time limit



## Player
### Walking `Left and Right on the D-Pad`
The character can walk either left or right with a constant movement speed of 3 tiles per second. By pressing Up/Down on the D-Pad, the player can go up or down stairs. It was probably implemented to avoid having to use slopes. > We plan on making movement more dynamic by adding acceleration and deceleration. If we have time, we could also add actual slopes for the stairs.

### Crouching `Down on the D-Pad`
The player crouches, making their hitbox smaller and allowing them to use the whip lower down. 

### Jumping `A button` 
The player can jump up to 2 tiles and 4 pixels off the ground. They can jump while moving, but they'll lose all control after leaving the ground. In other words, you maintain your horizontal velocity no matter what it was. 
> Frankly, this feels terrible; we will change this so that you can move mid-jump and add variable jump height. 

### Attacking `B button`  
When the " B " button is pressed, Simon cracks his whip after a small delay. It extends horizontally 2 tiles on levels 1 and 2 and 3 tiles on level 3 . It hits all enemies that come into contact with it. It deals 1 damage on level 1 and 2 damage on levels 2 and 3 . If an enemy does not die, it gets stunned for (??) seconds. The whip can be used while jumping or crouching . 
> We plan on adding vertical attacks. 

### Alt Attack `B button + Up on the D-Pad`  
When attacking while pressing up on the D-Pad, Simon throws one of the many secondary weapons that can be found throughout the game. Once used, they consume heart collectibles . 
> Since we'll have vertical attacks as well, we will have to use a different button for the Alt  Attack. ### Hurt  When touched by a hazard or an enemy, the player is knocked back 2 tiles and loses health. 

### Death  
When the player is hit by certain traps, falls off the screen, or reaches 0 health, the player dies, losing one life and starting them back at a checkpoint. 
> As we plan to have a continuous screen, there won't be a punishment for falling in most cases, apart from a small setback in progression. 

## Objects
### Walls and Floor
Prevent players from going out of bounds and serve as platforms to walk upon. They can contain secrets, such as the mythical wall chicken. The player can pass through them if approached from the bottom.

### Destructable Objects
Candles and torches can be destroyed by the player, dropping some loot. This loot can be random or object-specific. When the player has a level 1 whip, the randomness is weighted toward giving them a whip level-up.

### Stairs
Pressing up or down on the D-pad allows the player to go up or down the stairs.

### Projectiles
Enemies such as the Bone Pillar or the Mermen can shoot projectiles that travel horizontally at a constant speed and inflict varying amounts of damage.

### Loot
* Small hearts <img width="8" height="8" alt="imatge" src="https://github.com/user-attachments/assets/ccb32c0e-43f5-4cc4-b22c-ce1c819cb295" />
* Big hearts  <img width="12" height="10" alt="imatge" src="https://github.com/user-attachments/assets/c5a2f042-b7c3-4f67-aeb8-4a3212b48fb8" />
* Sub-Weapons 
* Morning Star (Whip Upgrades) <img width="16" height="16" alt="image" src="https://github.com/user-attachments/assets/31ffb1ae-8cdb-4899-8270-f56e84704888" />
* Roast (heals player partially) <img width="16" height="13" alt="image" src="https://github.com/user-attachments/assets/e7f39c3e-b751-4b9b-9944-0fb25adc40c2" />
* Money Bag <img width="14" height="15" alt="image" src="https://github.com/user-attachments/assets/0f0829dd-36fc-4f62-aabd-70f91cf4e697" />
* Rosary (destroys all enemies onscreen) <img width="16" height="17" alt="image" src="https://github.com/user-attachments/assets/17efe7f8-94f9-4c79-ac62-39937232bbd4" />
* Invinciblity Potion <img width="13" height="16" alt="image" src="https://github.com/user-attachments/assets/9ab11fd2-74a9-4a71-8802-a4a472a9d832" />
* Spirit Ball (heals player fully) <img width="14" height="14" alt="image" src="https://github.com/user-attachments/assets/3bcb87d4-7508-4c03-aea0-fe2ff1d0992d" />
* 1-Up <img width="16" height="11" alt="image" src="https://github.com/user-attachments/assets/b241274b-e2c8-4a27-a402-f4dd88b88dfc" />
* Double Shot (Use Sub-Weapons twice) <img width="14" height="14" alt="image" src="https://github.com/user-attachments/assets/3eac339c-e9d8-4c18-9427-1f13f412efe8" />
* Triple Shot (Use Sub-Weapons thrice) <img width="13" height="14" alt="image" src="https://github.com/user-attachments/assets/a290591e-2404-4493-aed3-2f9929ed4a4d" />
* Crown <img width="15" height="16" alt="image" src="https://github.com/user-attachments/assets/c613ca88-bc32-4e04-a993-d05ca5d9e000" />
* Treasure Chest <img width="15" height="11" alt="image" src="https://github.com/user-attachments/assets/c8b5fd84-557c-42b4-b742-29f83d432077" />
* Moai Head <img width="8" height="16" alt="image" src="https://github.com/user-attachments/assets/ae13abcf-e1bb-480e-b0ad-12241933cae7" />


## Sub-Weapons
### Axe <img width="16" height="14" alt="image" src="https://github.com/user-attachments/assets/16941de7-5bd9-42a7-b37f-8f1e91f5d1be" />
The player throws an axe in a parabolic trajectory. It goes up to 6 tiles horizontally in front of the player when it reaches the player's y-level. Its max height is about 3 tiles above the player.

`COST: 1 DMG: 2` 

### Cross <img width="15" height="14" alt="image" src="https://github.com/user-attachments/assets/513b80fd-2c6b-4c53-a338-b5c9511ba6db" />
Throws a cross that travels 9 tiles horizontally in front of the player before returning like a boomerang. It either hits the player and stops, or it goes off-screen.

`COST: 1 DMG: 2` 

### Holy Water <img width="13" height="17" alt="image" src="https://github.com/user-attachments/assets/01c0d1a3-533a-4080-88ae-1b2446823412" />
Is thrown 2 tiles in front of the player. Once it hits the ground it creates a fire that can hit multiple times.

`COST: 1 BASE DMG: 1` 

### Dagger <img width="16" height="7" alt="image" src="https://github.com/user-attachments/assets/a88876eb-6405-4599-b456-ace68021971c" />
The dagger is thrown horizontally at a constant speed.

`COST: 1 DMG: 1` 

### Stop Watch <img width="16" height="17" alt="image" src="https://github.com/user-attachments/assets/0681d11b-f41f-4abb-b98a-1e4883c85756" />
It stops time for 3.5 seconds

`COST: 5 DMG: 0` 


## Monsters
DISCLAIMER, THESE ARE ONLY FROM LEVEL 1!

### Zombies <img width="16" height="31" alt="imatge" src="https://github.com/user-attachments/assets/2bade58c-a847-415f-be28-0a06e346eeea" />
Can spawn in certain areas of the map. They spawn at the edge of the screen and move with a constant speed to the other side.

`HP: 1 DMG: 2 PNT: 100`




### Bats <img width="17" height="16" alt="imatge" src="https://github.com/user-attachments/assets/7b1df43d-07a3-4c89-840b-9495d16e02ac" />
Swoops to the player's y level when they are 3 tiles away. They can also spawn outside of the screen and swoop in.
`HP: 1 DMG: 2 PNT: 200`


### Bone Pillar <img width="16" height="32" alt="imatge" src="https://github.com/user-attachments/assets/f6cc05a4-e724-4e9a-818c-9f8292fddf13" />
Shoots two fireballs every 4 seconds.


`HP: scales with whip (8/12) DMG: 2 PNT: 400`

### Panther <img width="24" height="15" alt="imatge" src="https://github.com/user-attachments/assets/5392a84a-1a73-46d7-8381-fad30cd1d03e" />

Pounces on the player when they are 3 tiles away.

`HP: 1 DMG: 2 PNT: 200`


### Merman <img width="17" height="32" alt="imatge" src="https://github.com/user-attachments/assets/7f049842-cfac-4e27-bf42-1789c0c07934" />
The Merman emerges from the water, overshoots the floor, and lands. It walks forward and back seemingly randomly and shoots a fireball at the player.

`HP: 1 DMG: 2 PNT: 300`

## Vampire Bat <img width="48" height="22" alt="imatge" src="https://github.com/user-attachments/assets/b4ffeb2e-c642-4e34-8321-2a168d21bd6d" />
The vampire bat is the first boss. It attacks you once you walk all the way to the end of its corridor. It chooses a position on the screen and swoops toward it, stands still for a couple of seconds, and does it again. When standing still, it can launch a fireball at the player.

`HP: 12 DMG: 2 PNT: 3000`


## Levels
All levels are basically composed of a long horizontal room with platforms and stairs connecting them. Hazards may include traps and enemies. Enemies progressively deal more damage to Belmont. In the Second to last levels, you can take only take three hits before you die, in contrast to the first and second levels, where you can take up to six!

### Level 1
Begins with a small stretch free of enemies so that you can learn the mechanics. It also includes some torches to teach you the crucial looting mechanic. It continues with a fairly easy corridor with weak monsters. It then introduces the stairs. Fast forward a couple of rooms that introduce a couple of enemies, we have our first boss, the vampire bat. Before the boss arena we have a small room with some torches. These will invariably give you at least one whip level up and an axe sub-weapon.


### Level 2
Level two raises the difficulty a bit. It introduces the spear knight, the first enemy that cannot be killed in one hit (aside from the vampire bat). It then proceeds to introduce arguably the most frustrating enemy in the game, the Medusa heads. A couple rooms later, it introduces insta-kill spike traps that come down from the ceiling. The boss here is a Gorgon named Queen Medusa.

### Level 3
This level introduces blue skeletons and the Fleamen, whose erratic movements are very difficult to deal with. Later, it introduces crows. It ends with a long corridor filled with crows and bone pillars. Lastly , the bosses in this level are two Mummies.

### Level 4
Level 4 plunges you underground to a sewer-like stage where mermen attack you. In this level, every enemy hits you for 3 damage instead of 2, like in the earlier levels. This is where the game starts getting really hard. Once you reach the surface, giant eagles start raining Fleamen on you! You later arrive at some tunnels where bone dragons block your path. After that, you face Frankenstein and Igor. Igor cannot die and has the movement of a Fleaman; added to that, the fact that he shoots fireballs at you makes this fight the most difficult so far.

### Level 5
In this level, all enemies deal 4 damage. It also introduces the axe knights, who are tanky and throw boomeranging axes at you. It also introduces the red skeletons, which work like Dry Bones in Super Mario; if you kill them, they crumble into a pile of bones and come back a few seconds later. If you get through a hallway with 3 axe knights while Medusa heads fly around you, you face Death itself. This boss was so hard that I had to use cheats to give me one health refill for every attempt.

### Level 6
This is the final level ; all enemies deal 4 damage here as well. The level starts with a bridge filled with vampire bats (the boss from level 1). Then there is a stretch where you deal with blue skeletons and giant eagles who throw fleamen at you. After that, you face Dracula. This boss has two phases ; both are very, very hard. At this point, without save states and health cheats, I wouldn't have been able to beat this level, at least not without months of attempts.

> It is clear that the design sensibilities of the '80s were very different from our contemporary ones. Back then, games had to squeeze as much content as they could from very little storage, and on the consumer's side, games were very expensive, and they didn't want to buy games that could be beaten quickly.


***


Enemy stats and loot taken from [Castlevania Crypt](https://www.castlevaniacrypt.com/cv-enemies/)
