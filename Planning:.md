Game Planning: Jet-pack Joyride / flappy bird inspired game

How do you win?

  Survive as long as possible, player score and meters travelled will increase as you go.
 


How do you lose? 
***


- touching an enemy/obstacle or being hit with enemy projectile (missile)
- falling too far past the canvas 



How do you play the game/ controls? 
  
Up and down arrow for vertical movement (arrow clicks)
space bar to fire weapon (space-bar click)

What sprites are involved? 

- player sprite
- missile sprite || enemies that will kill player
- scientist/civilian sprite (these will count up score when killed)

How does each sprite behave? 

What variables/ constants will you need?
  player vars: 
 const PLAYER_XSIZE
 const PLAYER_YSIZE 
 const PCAR_SIZE 
 playerXpos, playerYpos, playerSize (const), playerXspeed, playerYspeed 

  enemy vars:
 const ENEMY_SIZE 
 const ENEMY_WIDTH 
 const ENEMY_HEIGHT
 enemyXpos, enemyYpos, enemyXspeed, enemyYspeed, enemySize (const)
 gameRun = true // this is for running game and game over 

 setup   = random enemyYpos and enemyXspeed for enemies 
 setUp2  = random enemyYpos spawn on canvas.width for enemies
 
Update the sprite behavior to be pseudo code with conditions and vars  
