"screen" is some object of a client-defined class which is a child of the Screen class:
https://github.com/dunnololda/scage/blob/master/src/main/scala/com/github/dunnololda/scage/ScageScreen.scala#L14

In short it is just a class with a game loop. You can start another game loop from the main screen using the run() method - i.e, run another screen (in your app it could be: open the inventory, help, some kind of menu, etc) then exit from it using the stop() method.

stop() will stop the current "screen", stopApp() will stop the whole program. If your program has only one "screen" these are the same.

