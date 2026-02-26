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
The character can walk either left or right with constant movement. By pressing Up/Down on the D-Pad, the player can go up/down stairs. Tis was probably implemented to avoid having to use slopes.
> we plan on making movement more dynamic by adding, acceleration/deceleration. If we have time we could also add actual slopes for the stairs.

### Crouching `Down on the D-Pad`
The player crouches, making their hitbox smaller and allowing them to use the whip lower down.

### Jumping `A button`
The player can jump up to (?) tiles. They can jump while moving, but they'll lose all controll after leaving the ground. In other words, you maintain your horizontal velocity no matter what it was.
> Frankly, this feels terrible, we will change this so that you can move mid-jump and add variable jump height.

### Attacking `B button`
When the "b" button is pressed, Simon cracks is whip after a small delay. It extends horizontally (?? - ??) tiles (depending on the whip's level) and hits all enemies that come into contact with it. If an enemy does not die, it gets stunned for (??) seconds. The whip can be used while jumping and Crouching.
> We plan on adding vertical attacks

### Alt Attack `B button + Up on the D-Pad`
When attacking while pressing up on the D-Pad, Simon throws one of the many secondary weapons that can be found throughout the game. One used, they consume heart collectables.
> Since we'll have vertical attacks as well, we will have to use a different button for the Alt-Attack

### Hurt
When touched by a hazard or an enemy, the player is knocked back 2 tiles and loses health.

### Death
When the player is hit by certain traps, falls under the screen or hits 0 health, the player dies, removing one life and starting them back to a checkpoint.
> As we plan to have a continuous screen, there won't be a punishment for falling in most cases, apart from a small setback in progression.

## Objects
### Walls / Floor
Prevent player going out of bounds and serve as platforms to walk upon. Can contain secrets, such as the mythical wall chicken. The player can go through them if approached from the bottom.

### Destructable Objects
Such as candles and torches can be destroyed by the player, dropping some loot.

### Stairs
Pressing Up or Down on the D-Pad, allows the player to go up or down the stairs.

### Projectiles
Enemies such as the Bone Pillar or the Mermen can shoot projectiles that travel horizontally with a constant speed and do varying amounts of damage.

### Loot
* Small hearts <img width="8" height="8" alt="imatge" src="https://github.com/user-attachments/assets/ccb32c0e-43f5-4cc4-b22c-ce1c819cb295" />
* Big hearts  <img width="12" height="10" alt="imatge" src="https://github.com/user-attachments/assets/c5a2f042-b7c3-4f67-aeb8-4a3212b48fb8" />
* Sub-Weapons 
* Morning Srar (Whip Upgrades)
* Roast (heals player partially)
* Money Bag
* Rosary (destroys all enemies onscreen)
* Invinciblity Potion
* Spirit Ball (heals player fully)
* 1-Up
* Double Shot (Use Sub-Weapons twice)
* Tripple Shot (Use Sub-Weapons thrice)
* Crown
* Treasure Chest
* Moaui Head


## Monsters

### Zombies <img width="16" height="31" alt="imatge" src="https://github.com/user-attachments/assets/2bade58c-a847-415f-be28-0a06e346eeea" />
Can spawn on certain areas of map. Spawn on the edge of the screen and move with constant speed to the other side.

`HP: 1 DMG: 2 PNT: 100`




### Bats <img width="17" height="16" alt="imatge" src="https://github.com/user-attachments/assets/7b1df43d-07a3-4c89-840b-9495d16e02ac" />
Swoops to player's y level when they're (??) tiles away. 

`HP: 1 DMG: 2 PNT: 200`


### Bone Pillar <img width="16" height="32" alt="imatge" src="https://github.com/user-attachments/assets/f6cc05a4-e724-4e9a-818c-9f8292fddf13" />
Just stands there, MENACINGLY! Also shoots two fireballs every (??) seconds.


`HP: 6 DMG: 2 PNT: 400`

### Panther <img width="24" height="15" alt="imatge" src="https://github.com/user-attachments/assets/5392a84a-1a73-46d7-8381-fad30cd1d03e" />

Pounces on player when they get (??) tiles away.

`HP: 1 DMG: 2 PNT: 200`


### Merman <img width="17" height="32" alt="imatge" src="https://github.com/user-attachments/assets/7f049842-cfac-4e27-bf42-1789c0c07934" />

`HP: 1 DMG: 2/4 PNT: 300`

## Vampire Bat <img width="48" height="22" alt="imatge" src="https://github.com/user-attachments/assets/b4ffeb2e-c642-4e34-8321-2a168d21bd6d" />

`HP: 12 DMG: 2 PNT: 3000`

Enemy stats taken from [Castlevania Crypt](https://www.castlevaniacrypt.com/cv-enemies/)
