A game is fixed step if it processes equal intervals of game time.  This does not necessarily mean that the `Update()` method is called at regular intervals, but rather than each step through the `Update()` method assumes the same interval of time has passed.

When a fixed step game experiences lag, one of the following may occur:
* The game may slow down and fall behind real-world time
* The game may drop frames in order to catch up to real-world time, which is usually done by processing `Update()` normally but skipping `Render()`

### Fixed step and framerates
A basic implementation of fixed step does not work well on displays that run at anything other than the native framerate of the game.