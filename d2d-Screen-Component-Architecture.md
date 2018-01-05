## Rationale
The d2d Screen-Component architecture is a hybridization of the Android Activity structure as well as the Java Swing component-based GUI builder. For those who are familiar, screens essentially function as Android Activities while components function almost exactly like Java Swing components. Screens are useful for breaking the life-cycle of the program into specific tasks or stages while components are useful for handling smaller specific sub-tasks. While these may sound similar, one way to visualize the difference would be to think of the screens as something that happens in a section of time whereas a component happens in a section of space. For example, a screen might be the game's splash screen or options screen whereas some components might be the buttons or text fields on those screens. A display can hold a screen, and a screen can hold various components. Of course, the entire Screen-Component architecture is not forced and specific parts can be avoided if not needed, but this architecture is highly recommended as it can help structure an application cleanly and is time-tested.

## Using Screens
**TODO**

## Using Components
**TODO**