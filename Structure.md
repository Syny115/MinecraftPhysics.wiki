```
`Rectangle floor = {0, 0, 100, 50};`
`Rectangle floorRecs[0] = floor;`

`for (int i = 0; i < floorRecs.size; i++) {`
    `isOnfloor = CheckCollisionRecs(playerRectangle, floorRecs[i]);`
`}`


`class Scene {`
    `int width, height;`
    `Rectangle levelColliders[10];`
    
    
    `Scene() {`
        
    `}`
    
    `Update(){`
        `if player exists()`
        `update player`
        `player.collisions`
        
        `for (loadEnemies)`
            `player.IsbeingHit(loadedEnemies[i].rec);`
    `}`
    
    
`}; `

`class Object {`
    `Texture2d sprite;`
`};`
 
`class Player {`
    `void VheckPlayerGround{`
        `cehoke point in rec`
    `}`
    `void IsBEingHit(Rectangle EnemyRec) {`
        `if (CheckCollisionRecs(playerRec, EnemyRec)) {`
            `GetHit();`
        `}`
    `}`
    `void GetHit() {`
        `life --;`
        `invinciblityTimer = 3;`
    `}`
    
    `void Update() {`
        
    `}`
`};`



`main`
```