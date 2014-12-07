Note: Everything we discuss in the documentation will cover creating a simple game using the C language.

### 1. Download an IDE:
There are many IDE's (integrated development environments) available to use for writing code. A few common IDE's, which are available free are:

[gedit](http://gedit.en.softonic.com/)

Xcode (only available for Macs - from the [Mac store](https://developer.apple.com/xcode/downloads/))

### 2. Create a C file
### 3. include the SDL libraries

This just requires writing: 

`#include <SDL2/SDL.h>` at the top of your code. 

### 4. Create a window

Type:

` SDL_Init(SDL_INIT_EVERYTHING);` 

To initialises the entire SDL library.

  `SDL_CreateWindow("Name of window", 100, 100, 640, 480, 0);` 

This creates the game window.
The text inside the brackets specifies 
* the title of the window, 
* the x position of the window - this can be a number as shown above or `SDL_WINDOWPOS_CENTERED` (make the window appear in the centre of your screen), or `SDL_WINDOWPOS_UNDEFINED` (undefined position, if you don't mind), 
* the y position of the window, `SDL_WINDOWPOS_CENTERED`, or `SDL_WINDOWPOS_UNDEFINED`, 
* the width of the window, the height of the window, flags - just use `0` for now.

`SDL_Delay(10000); ` 

* This inserts a pause for a set time in milliseconds.
 
`SDL_Quit();` 

* This shuts down SDL.

Now, save your file as a C file, naming it tutorial and compile it by:

* Opening the terminal
* find where you saved the c file by typing 
 `cd *foldername*` <enter> to access the folder where the file is saved
* You can type `ls` <enter> to list all files in your current location.
* If you need to start again and view all folders, type `cd` <enter>
* If you just need to view the folder above, which contains your current folder, type `cd ..` <enter>

if you can see your C file when typing `ls` <enter>, you know you're in the right place!

now type:
`gcc tutorial.c -o tutorial -pedantic -std=c99`
* tutorial.c is the name of your file
* tutorial (without the .c) is the name of the compiled file, which will be created after compiling your code

This will compile the file and you can now run it by typing 
`./tutorial` <enter> in the terminal
`./` is just to let the computer know you want to open a file in the current folder

You should see a window appear on the screen for 10000ms or 10seconds then disappear.

There won't be anything in the window because we haven't put anything there. Continue onto the next tutorial to learn how to change the colour of the window and how to put an image up...