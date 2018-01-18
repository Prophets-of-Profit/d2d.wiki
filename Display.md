# Display

See [Display.d](../blob/master/source/d2d/Display.d)

Display is the main part of the d2d application. It handles events and runs a main loop, including the Screen which it contains. 

### Constructor

|Constructor Arguments|Description|
|-|-|
|`this(int w, int h, SDL_WindowFlags flags = SDL_WINDOW_SHOWN, uint rendererFlags = 0, string title = "", string iconPath = null)`|Constructs a Display with the given width and height, SDL flags [[see here]](https://wiki.libsdl.org/SDL_WindowFlags), title, and the directory of the application icon's image.| 

### Data

|Variable|Description|
|-|-|
|`EventHandler[] eventHandlers`[[docs]](../blob/master/source/d2d/sdl2/EventHandler.d)|An array of all the EventHandler objects contained in the display. handleEvent() methods are run in application.|
|`int framerate`|The maximum framerate of the application. If VSync is enabled, this has no effect.|
|`private ulong _frames`|The total number of frames which have passed since this application was created.|
|`bool isRunning`|Whether or not the application is running. If set to false, the application will quit.|
|`private Keyboard _keyboard` [[docs]](../blob/master/source/d2d/sdl2/Keyboard.d)|The contained Keyboard object for handling keyboard events.|
|`private Mouse _mouse` [[docs]](../blob/master/source/d2d/sdl2/Mouse.d)|The contained Mouse object for handling mouse events and getting cursor properties|
|`Screen screen`[[docs]](../blob/master/source/d2d/Screen.d)|The Screen object contained by the application. Will run the Screen's onFrame() and draw() methods.|
|`private Window window`[[docs]](../blob/master/source/d2d/sdl2/Window.d)|The window of the application. See Window for more details.|

# Methods

|Method|Description|
|-|-|
|`@property ulong frames()`|Gets the private `_frames` variable.|
|`@property Keyboard keyboard()`[[docs]](../blob/master/source/d2d/sdl2/Keyboard.d)|Gets the Keyboard object contained in Display|


