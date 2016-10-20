# Assignment 1
Connect a LED and a button and use an interrupt to turn the LED off when the button is pressed.

# Assignment 2
Create a sketch that makes a LED blink faster each time we press a button. Use an interrupt.

# Assignment 3
Modify the last sketch and add another button that makes the LED blink slower each time we press the new button. Use an interrupt for the new button as well.

Assignments 4-6 don't require interrupts

# Assignment 4
Connect a joystick and write a function that reads the x and y values as well as detecting the button status. Create another function that outputs the values to the Serial monitor. Call these functions from your loop using pointers, references or value-parameters appropriately.

# Assignment 5
Modify the last sketch by adding an RGB LED and using the joystick to manipulate it's color via a function:
- Increasing the X axis should increase the LEDs red value
- Increasing the Y axis should increase the LEDs blue value
- Pressing the button should make the LED bright green (turning off red and blue)

# Assignment 6
Download and install the IR library from [https://github.com/z3t0/Arduino-IRremote].
Connect an RGB LED and an IR receiver. Create a sketch that reacts to pushing the number buttons as follows:
1. Turns on the green light
2. Turns on the red light
3. Turns on the blue light
4-6 Turns off the lights accordingly