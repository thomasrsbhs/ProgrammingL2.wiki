Game Planning: Jet-pack Joyride / flappy bird inspired game

***


How do you win?

  Survive as long as possible, and get the highest score you can. 
 


How do you lose?

- touching an enemy/obstacle or being hit with enemy projectile (missile)
- falling too far past the canvas 



How do you play the game/ controls? 
  
- arrow keys (for left & right), spacebar for up
  
- avoid missiles and lasers (survive as long as possible)


What sprites are involved? 

- player sprite
- missile sprite || enemies that will kill player
- powerup/shield sprite

How does each sprite behave? 

-  player sprite behaves with player input and will cycle between sprite animations (left, right and upward movement, will fall when inactive)
-  enemy missiles will spawn at a random position and move at a random speed for the player to evade. (enemies will only move horizontally)

What variables/ constants will you need?
  player vars: for movement speeds, and player collisions 
        const PLAYER_SIZE = 25;
        var playerXpos = 200 - PLAYER_SIZE;
        var playerYpos = 0;
        var playerXspeed = 5;
        var playerYspeed = 5; 

  enemy vars: for enemy movements, collision and array info
        const ENEMY_SIZE = 25;
        var enemyXpos = 200 - ENEMY_SIZE;
        var enemyYpos = 200 - ENEMY_SIZE;
        var enemyXspeed = 5;
        var enemyYspeed = 5;
powerup vars: for powerup movements, collisions with player & affects
        const POWER_SIZE = 25;
        var powerXpos = 400 - POWER_SIZE;
        var powerYpos = 200 - POWER_SIZE;
        var powerXspeed = 5;
        var powerYspeed = 5;
        var totalPowers = 1;


key presses: for when keys are not pressed

        var spaceKeyPress = false;
        var leftKeyPress = false;
        var rightKeyPress = false;
        var upKeyPress = false;
        var downKeyPress = false;

key codes: key numbers to link with key actions for movement
        const SPACE_KEY = 32;
        const LEFT_KEY = 37;
        const RIGHT_KEY = 39;
       
game: for score, deaths, lives, start & end information
        var score = 0;
        var lives = 3;
        var deaths = 0;
        var gameRun = true; // this is for running game and game over cases
        var settingUp = true; // for setting up player positions and enemy positions when gameRun = true


difficulty vars: basic difficulty info, that will adjust when player selects difficulty
        var totalEnemies = 4;
        var maxSpeed = 0;
        var minSpeed = 0;

var difficulty = ''; // vars for difficulty prompt
        var difficultyPass = false; //when difficulty prompt is entered false

var userName = ''; //username text prompt, player enters their name here
        var userPass = false;

 setup   = random enemyYpos and enemyXspeed for enemies array  
 setUp2  = random enemyXpos spawn on canvas.width for enemies
 

