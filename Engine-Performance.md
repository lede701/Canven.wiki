# Game Engine Performance

Games are always task intensive and so far the little bit of code has shown that this engine might have a decent future.  For a test the current testing project I have been working on I added an auto spawning process that would shoot 36 balls a second into the game field.  Here is a screen shoot of the results:

![Canven Test](http://www.zaxisstudios.com/images/canven/canven-20161021.PNG)

The FPS never failed to stay tacked at 60 frames per second.  The surprising part is the crappy physics engine I created performed decently for this test.  Even in subsequent tests where I let it run for longer it was able to reach 2K+ entities to track.  This is by no means a conclusive test but as a start this shows the potential of Canvas and will require more tests to get a better idea of the performance we can expect from such type engines.

If you run your own tests on this code base please send me your results so they can be publish for others to see.