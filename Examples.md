
Below are example games and tech demos created with Scage. Links to the source code are available. You can also run any of this games using the link "Launch Demo" in the footer of each game. Demos are in format of Java Webstart (jnlp launch files), so only Java (7 or 8) is required to run them.

When first click "Launch Demo" on modern java versions you may get the error: "Application Blocked by Java Security". To avoid this you need to add the site to the exception list. 

Type in console: javaws -viewer. This will open Java WebStart settings. Open the Security tab and below you can see "Exception Site List". Add to the list this site: "https://dunnololda.github.io" and try again.

Then you will likely get "Security Warning" because of self-signed certificate. Although I use the self-signed one you can at least be sure it is me because the app will download to you over https from my github page. Certificate details:
CN=github.com/dunnololda,
OU=github.com/dunnololda,
O=github.com/dunnololda,
L=Moscow,
ST=Russia,
C=RU
So, you can check the checkbox "I accept the risk..." and then click Run.

###Tetris

Simple tetris clone. Controls: arrow keys, spacetab - pause.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/tetris/src/main/scala/su/msk/dunno/tutorials/tetris/Tetris.scala) 

![Tetris Screenshot](https://dunnololda.github.io/pics/tetris.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/tetris/run.jnlp)

###Snake

The Snake clone. Controls: arrow keys.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/snake/src/main/scala/su/msk/dunno/scage/tutorials/snake/Snake.scala)

![Snake Screenshot](https://dunnololda.github.io/pics/snake.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/snake/run.jnlp)

###Arcanoid

The physics demo. Bounce ball to blocks to make them disappear and bring you points. Controls: left and right arrow keys.

[Source Code](https://github.com/dunnololda/scage-projects/tree/master/Scarcanoid/src/main/scala/su/msk/dunno/scar)

![Arcanoid Screenshot](https://dunnololda.github.io/pics/scaranoid.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/scarcanoid/run.jnlp)

###Life

The "Tracers"-framework example. Conway's Game of Life, the model of "glider gun". Press spacetab to start the process.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/life/src/main/scala/su/msk/dunno/scage/tutorials/life/Life.scala)

![Life Screenshot](https://dunnololda.github.io/pics/life.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/life/run.jnlp)

###Uke

The physics and texture handling demo. Run and jump avoiding abysses and obstacles. Controls: Z to jump, X to destroy obstacle, down arrow key to fast land after high jump.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/uke/src/main/scala/su/msk/dunno/scage/uke/Uke.scala)

![Uke Screenshot](http://dl.dropbox.com/u/11297078/public_pics/uke.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/uke/run.jnlp)

###Runnegun

Some kind of a top-down shooter. Shoot down circles and avoid enemy bullets. Controls: WASD to move, left mouse button to shoot.

[Source Code](https://github.com/dunnololda/scage-projects/tree/master/runnegun/src/main/scala/su/msk/dunno/runnegun)

![Runnegun Screenshot](http://dl.dropbox.com/u/11297078/public_pics/runnegun.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/runnegun/run.jnlp)

###Jet Flight

The texture handling example. Control a plane against very simple AI bot. Fly with left and right arrows, speed-up with up-arrow, shoot with left control.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/jetflight/src/main/scala/net/scage/tutorial/jetflight/JetFlight.scala)

![JetFlight Screenshot](https://dunnololda.github.io/pics/jetflight.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/jetflight/run.jnlp)

###Net Flight: A Network Game Example

This is a modification of the game above to support multiple players to play on one server. Players can control their planes with right and left arrow keys and shoot with left ctrl key. There are health bars on the field which increase player's health when player grab them. When player dies he respawns in a random position.

[Server-side Code](https://github.com/dunnololda/scage-projects/blob/master/jetflight/src/main/scala/net/scage/tutorial/netflight/NetFlight.scala)

[Client-side Code](https://github.com/dunnololda/scage-projects/blob/master/jetflight/src/main/scala/net/scage/tutorial/netflight/NetFlightClient.scala)

![NetFlight Client Screenshot](https://dunnololda.github.io/pics/netflight-client.png)

###Blases

Shoot bubbles to reach the finish point. The game demonstrates i18n, resolution changing, one way to create game interfaces and some other things.

[Source Code](https://github.com/dunnololda/scage-projects/tree/master/blases)

![Blases Screenshot](https://github.com/dunnololda/scage-projects/raw/master/blases/blases.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/blases/run.jnlp)

###Pong

A very simple clone of Classic Pong (of its realization in [Nicol Examples](https://github.com/philcali/Nicol-examples/tree/master/pong) actually). Control paddles with mouse. The ball speed is slightly increased as you bounce it from the paddles.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/pong/src/main/scala/net/scage/projects/pong/Pong.scala)

![Pong Screenshot](https://github.com/dunnololda/scage-projects/raw/master/pong/pong.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/pong/run.jnlp)

###Space War

A game about conquering planets with starships to rule the entire universe!

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/spacewar/src/main/scala/net/scageprojects/spacewar/SpaceWar.scala)

![SpaceWar Screenshot](http://dl.dropbox.com/u/11297078/public_pics/spacewar2.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/spacewar/run.jnlp)

### Stalingrad Defence

Very simple Tower Defence game. Place towers with the left mouse button and delete them with the right. Enemies are going from the top to the bottom and they use a pathfinding algorithm to avoid towers.

[Source Code](https://github.com/dunnololda/scage-projects/blob/master/td/src/main/scala/net/scageprojects/td/stalingrad/StalingradDefence.scala)

![Stalingrad Defence Screenshot](http://dl.dropbox.com/u/11297078/public_pics/td2.png)

[Launch Demo](https://dunnololda.github.io/scageprojects/td/run.jnlp)