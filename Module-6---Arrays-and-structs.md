# Assignment 1
Create a sketch that stores 100 values from a potentiometer in an array
Create functions that calculate the following values and output them to the Serial monitor:
1. Sum
2. Average
3. Minimum and maximum
4. Median
The last value is difficult. You either have to sort the array or somehow find the value(s) that have the same number of values that are larger and smaller. This [link](http://www.cplusplus.com/forum/general/97463/) contains information about a relatively simple way of sorting the array.

# Assignment 2
Modify the sketch from the previous assignment so that it stores the values in an array of structs containing the fields:
- int data
- unsigned long time
Use millis() to store the time for each measurement.
Output both the time and the values from the previous assignment where relevant.