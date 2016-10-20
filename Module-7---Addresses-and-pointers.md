# Assignment 1
We have the following loop-method in our sketch:
void loop(){
  int number1 = -2;
  int number2 = -7
  int number3 = -4;
  number1 = abs(number1);
  abs2(number2);
  abs3(&number3);
  Serial.print(number1);
  Serial.print(number2);
  Serial.println(number3);
}
Create the functions abs1(), abs2() and abs3() so that the program compiles and outputs "274"

# Assignment 2
We have the following loop-method in out sketch:
void loop(){
  int number;
  int factors[20];
  initialize(...);
  getNumber(...);
  getFactors(...);
  output(...);
}
Replace "..." with the appropriate parameters to:
- Initialize all factor array values to 0
- Get a number from the user and put it in number
- Calculate all number's factors and put them in the factors array
- Output the answer in the format: number=factorxfactorxfactor