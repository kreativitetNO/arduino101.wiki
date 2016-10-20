# Assignment 1
Set up a LED and a button and write a sketch that makes the LED light for 5 seconds and be dark for 5 seconds. This is just about the same as an earlier assignment. When you press the button, the LED should light constantly.

Notice how you have to hold the button down until the blinking completes an on/off-sequence before it lights continually.

# Assignment 2
Up until now, we've used delay([milliseconds]) to make things slow down and last longer. The problem is that while an Arduino is in a delay, it won't do anything else (including reading a button value).

millis() is a function that returns the amount of milliseconds that has passed since the Arduino rebooted. We can store this in a variable type called long. long can store larger values than int. Example: long now = millis();

Check out the sample called "Blink without delay" by starting the Arduino IDE and navigating to File->Examples->02.Digital->BlinkWithoutDelay. Try to understand how it works.

Update your sketch from the previous assignment to utilize this new technique.

# Assignment 3
Connect a LED and create a sketch that:
- Makes it blink progressively slower starting at 10ms and slowing down to 5s using a for-loop.
- The same using a while-loop.

# Assignment 4
Add a button to the previous assignment that resets the delay to 10ms.

# Assignment 5
Create a sketch that makes a LED blink 5 times (0.5s on/0.5 off) and then stops doing anything.

# Assignment 6
Connect a buzzer, 2 buttons and a LED. Write a sketch that works as a combination lock. If you press button 1, then button 2, the LED should light to indicate success. Any other combination should indicate failure.