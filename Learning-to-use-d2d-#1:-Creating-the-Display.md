# Welcome!

This is the first part of a step-by-step tutorial that goes through all of the functionality in d2d, how it is used, and the various ways it can be useful. To start, we will be creating the HelloWorld-mk1 project. 

All of the example programs can be found here (TODO)

## Using Dub

d2d is a Dub registered package. It is not necessary to use Dub to use d2d, but it makes it much easier.

To initialize a Dub package, open a command prompt and go to an empty folder where you wish to create your project. Then, if Dub is installed, type `dub init`. You will be asked several questions about various specifications about your project. Enter these, and when you reach dependencies, simply type d2d as shown below.

TODO: add image

Your Dub project is then complete! It will already have started making some code for you in source. If you want to run the project, simply type dub run when in the base directory. If you want to make changes to any of the fields entered while initializing the project, they are saved in `dub.json`.

## SDL2 Libraries

The next thing you will need to do is download all of the SDL2 libraries. SDL2 is the graphics library which d2d builds from. If you are using linux, then there you will not need to do anything. On Windows, you will need to download all of the binaries for SDL2 (.dll files). You can find the base binaries [here](https://www.libsdl.org/download-2.0.php). Other parts of SDL2 require futher binaries, which will be linked to in respective tutorials. Simply move the binaries into the base directory of the dub package and d2d will be ready to use!

## The Display Class

See [Display.d](../wiki/Display)

Finally, we are ready to start actually using d2d. The first class you will want to use with d2d is the Display class. Display handles the main game loop and incoming events. More details on how to use the display will be discussed in the future, but for now, we will focus on creating the display.

To create a Display, we can use the following code:
```D
import d2d;

void main() {
    Display myDisplay = new Display(640, 480, SDL_Window_Flags, 0, "This is a test");