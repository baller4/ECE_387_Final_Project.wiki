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

  //if the erasePin is pressed
  if(digitalRead(erasePin) == HIGH) {
    TFTscreen.background(0, 0, 0);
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

## Combined Sections