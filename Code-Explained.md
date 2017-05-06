* [RF Transceivers](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#rf-transceivers)
* [Etch A Sketch](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#etch-a-sketch)
* [RC Car](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#rc-car)
* [Combined Sections](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#combined-sections)

## RF Transceivers

[Full Etch A Sketch Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

[Full Car Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/carCode.ino)

The functions used by the transceivers was used in both the Etch A Sketch code and Car code. In this section, the essential parts of the methods that use RF are explained. Before the void setup() {}, a radio can be declared like so...
```
RF24 radio(CE_PIN, CSN_PIN); //initialize the Radio

const byte masterAddress[5] = {'T','X','a','a','a'};
const byte slaveAddress[5] = {'R','x','A','A','A'};
````
Then in the setup to start the radio, the begin() function must be called and the data rate, channel, writing address, and reading address must be set.
```
void setup() {
  //RADIO SETUP
  radio.begin();
  radio.setDataRate(RF24_250KBPS);
  radio.setChannel(107);
  radio.setPALevel(RF24_PA_MIN);
  
  radio.openWritingPipe(slaveAddress);
  radio.openReadingPipe(1, masterAddress);
}
````
Below is the send() and readData() functions used by both the Etch A Sketch and Car. The send() function stops the transceiver from listening for data, writes a character array to the address defined in the setup, and resumes listening.
```
void send() {
  radio.stopListening();
  bool rslt;
  rslt = radio.write(&data, sizeof(data)); //char data[]
  radio.startListening();
}
````
The readData() function simply determines if there is data available to read, and if there is it stores the data in a character array. It is vital that data from send() and dataIn() in readData() are the same size or else not all the data will be sent/received.
```
void readData() {
  if (radio.available()) {
    radio.read(&dataIn, sizeof(dataIn)); //read the data and store it in char dataIn[]
  }
}
````
The Etch A Sketch also uses a modified version of the send() function, where a char can be inputted as a parameter. This function is used to send both the execute and erase signal to the car. It is almost exactly the same as before except the input char c is added to the array char cArr[], which gets sent.
```
void sendChar(char c) {
  char cArr[] = {c};
  radio.stopListening();
  bool rslt;
  rslt = radio.write(&cArr, sizeof(cArr));
  radio.startListening();
}
````

## Etch A Sketch

[Full Etch A Sketch Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

Similarly to the transceivers, the LCD screen must be declared before the setup like below.

```
TFT TFTscreen = TFT(CS_PIN, DC_PIN, RST_PIN); //initialize the LCD screen

// initial position of the cursor
int xPos = TFTscreen.width() / 2;
int yPos = TFTscreen.height() / 2;
````
In the setup the following code is used to start the LCD screen and make the initial background black to draw on.
```
void setup() {
  //start the screen
  TFTscreen.begin();
  //make the background black
  TFTscreen.background(0, 0, 0); //background(blue, green, red)
}
````
The draw() function below when put in the void loop() by itself will allow for continuous drawing until the user presses the erase button. Values from the potentiometers are read, these values are mapped to between -2 and 2, and that mapped value is added to the x or y position of the cursor. Four if statements are used to create a boarder to make sure the cursor stays on the screen.
```
void draw() {
  //read the potentiometers on A0 and A1
  int xValue = analogRead(A0);
  int yValue = analogRead(A1);

  //map the read values to incremental values
  int mappedX = map(xValue, 0, 1023, 2, -2);
  int mappedY = map(yValue, 0, 1023, -2, 2);
  
  //update the x and y positions
  xPos = xPos + mappedX;
  yPos = yPos + mappedY;

  //set the screen's boarders
  if (xPos > 159) {
    (xPos = 159);
  }
  if (xPos < 0) {
    (xPos = 0);
  }
  if (yPos > 127) {
    (yPos = 127);
  }
  if (yPos < 0) {
    (yPos = 0);
  }

  //draw the point
  TFTscreen.stroke(255, 255, 255); //(255, 255, 255) is white
  TFTscreen.point(xPos, yPos);

  //if the erase button is pressed
  if(digitalRead(erasePin) == HIGH) {
    TFTscreen.background(0, 0, 0); //make the background black again
    reInitPos();
  }

  delay(33);
}
````
The method reInitPos() used in the draw() method is a simple function that brings the cursor back to the center of the screen when it is reset.
```
void reInitPos() {
  xPos = TFTscreen.width() / 2;
  yPos = TFTscreen.height() / 2;
}
````

## RC Car

[Full Car Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/carCode.ino)

Below are the methods that were created using the SeeedMotorShieldV2 library. The two functions that were used to make these methods are the speed(selectMotor, setSpeed) and brake(selectMotor). The inputs to these functions range from -2 to 2, as they are the values from the Etch A Sketch.

The first method is to move the car either forward or backward. It simply sets both motors to the same speed.
```
void verticalMove(int a) {
  a = map(a, -2, 2, -100, 100);
  motor.speed(0, a); //move motor 0
  motor.speed(1, a); //move motor 1
}
````
The turning method stops one of the motors and sets the other motor to the desired turn intensity.
```
void turn(int t) {
  if(t > 0) { //right turn, moves left motor
    t = map(t, -2, 2, 0, 100);
    motor.brake(0);
    motor.speed(1, t);
  }
  if(t < 0) { //left turn, moves right motor
    t = t * -1; //to match turn speed
    t = map(t, -2, 2, 0, 100);
    motor.speed(0, t);
    motor.brake(1);
  }
}
````
The stop car method is very easy to understand. All it does is stop both motors completely.
```
void stopCar() {
  motor.brake(0); //stop motor 0
  motor.brake(1); //stop motor 1
}
````
Finally, the move car method utilizes the previous three methods to encapsulate the logic used in moving the car. A non-zero x value translate to some degree of turning, and a non-zero y value means the car should move vertically at some speed. If both x and y are non-zero, then the car should move both vertically and horizontally. If they are both zero then the car should stop. If x is zero and y is not, then the car will only move forward or backwards. Given the opposite case where y is zero and x is not, then the car will only turn.
```
//moveCar(int x, int y) method combines the use of verticalMove(int a), turn(int t), and stopCar()
void moveCar(int x, int y) {
  if((x != 0) && (y != 0)) {
    verticalMove(y);
    turn(x);
  }
  else if(x == 0 && y == 0) {
    stopCar();
  }
  else if(x == 0) {
    verticalMove(y);
  }
  else if(y == 0) {
    turn(x);
  }
}
````

## Combined Sections

The following blocks of code that are explained pull from all the previous sections above. This section explains the crucial logic that makes this project work.

```
//Etch A Sketch Loop
void loop() {
  
  while(drawing) {
    draw();
  }
  
  TFTscreen.background(0, 0, 255); //red to tell the user that the car is executing
  while(!done) {
    readData();
  }

  done = false;
  TFTscreen.background(0, 255, 0); //green to tell the user ready to draw again
  delay(2000);
  
  TFTscreen.background(0, 0, 0); //black
  drawing = true;
}
````

```
void draw() {

  ...

  xRelative = mappedX * -1; //x increment relative to user
  yRelative = mappedY;

  //data only is saved if one or the other is not 0
  if((xRelative != 0) || (yRelative != 0)) {
    index = index + 2;
    instructions[index-2] = xRelative;
    instructions[index-1] = yRelative;
  }
  if(index == 32) { //when one packet is filled
      send(); //send the packet
      drawingLength = drawingLength + 1; //increase the drawing length
      index = 0; //reset the packet
  }

  ...

  //if the erasePin is pressed
  if(digitalRead(erasePin) == HIGH) {
    TFTscreen.background(0, 0, 0);
    index = 0;
    drawing = false;
    drawingLength = 0;
    sendChar(erase); //send erase signal
    reInitPos();
  }
  //if the send pin is pressed or the maxImageLength is reached
  if ((digitalRead(sendPin) == HIGH)||(drawingLength == maxImageLength)) {
    TFTscreen.background(0, 0, 0);
    index = 0;
    drawing = false;
    sendChar(execute); //send execute signal
    drawingLength = 0;
    reInitPos();
  }
}
````

```
//Car loop
void loop() {
  //while the Etch A Sketch (the master) is sending image data
  while(!done) {
    readData(); //read the data
  }
  delay(5000);
  send(); //send the done signal
  done = false; //reset for another image
}
````

```
//Car's readData method
void readData() {
  
   ...

    //copy the read data into the 2D Array
    memcpy(carDirections[index], carData, 32);
    index = index + 1;
    
    if(carData[0] == 'B') { //'B' is the erase/restart signal from the master
      Serial.println("ERASE");
      index = 0; //"erase"
      done = true; //done with erasing
    }
    if(carData[0] == 'A') { //'A' is the execute signal from the master
      for(int i = 0; i < index-1; i++) { //for each array except the last which only contains image length
       for(int j = 2; j < 32; j = j + 2) {
         moveCar(carDirections[i][j-2], carDirections[i][j-1]);
         delay(200);
       }
      }
      stopCar();
      index = 0;
      done = true; //done without execution
    }
    if(index == maxImageLength) { //if the maxImageLenth is reached
      for(int i = 0; i < index; i++) {
       for(int j = 2; j < 32; j = j + 2) {
         moveCar(carDirections[i][j-2], carDirections[i][j-1]);
         delay(200);
       }
      }
      stopCar();
      index = 0;
      done = true; //done without execution
    }

  }
}
````