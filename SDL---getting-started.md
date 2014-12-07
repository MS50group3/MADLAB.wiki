Note: Everything we discuss in the documentation will cover creating a simple game using the C language.

### 1. Download an IDE:
There are many IDE's (integrated development environments) available to use for writing code. A few common IDE's, which are available free are:

[gedit](http://gedit.en.softonic.com/)

Xcode (only available for Macs - from the [Mac store](https://developer.apple.com/xcode/downloads/))

### 2. Create a C file
### 3. To use the SDL libraries, you must make sure to #include them in your code

This just requires writing: 

`#include <SDL2/SDL.h>` at the top of your code. 

### 4. Create a window

Paste:
 ` SDL_Init(SDL_INIT_EVERYTHING);` 

This initialises the entire SDL library.

  `SDL_CreateWindow("Name of window", 100, 100, 640, 480, 0);` 

This creates the game window.
The text inside the brackets specifies
the title of the window, the x position of the window - this can be a number as shown above or `SDL_WINDOWPOS_CENTERED` (make the window appear in the centre of your screen), or `SDL_WINDOWPOS_UNDEFINED` (undefined position, if you don't mind),

the y position of the window, `SDL_WINDOWPOS_CENTERED`, or `SDL_WINDOWPOS_UNDEFINED`, 

the width of the window, the height of the window, flags - just use `0` for now.

  `SDL_Delay(10000); ` 

This inserts a pause for a set time in milliseconds.
 
  `SDL_Quit();` 

This shuts down SDL.

To compile (run) your code:
Open the terminal, 