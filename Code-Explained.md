* [RF Transceivers](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#rf-transceivers)
* [Etch A Sketch](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#etch-a-sketch)
* [RC Car](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#rc-car)
* [Combined Sections](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#combined-sections)

## RF Transceivers

[Full Etch A Sketch Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

[Full Car Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/carCode.ino)

The functions used by the transceivers was used in both the Etch A Sketch code and Car code. Before the void setup() {}, a radio can be declared like so...

```
RF24 radio(CE_RADIO, CSN_RADIO); //initialize the Radio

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

Below is the send() and readData functions used by both the Etch A Sketch and Car. The send() function stops the transceiver from listening for data, writes a character array to the address defined in the setup, and resumes listening.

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

## Etch A Sketch

[Full Etch A Sketch Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

## RC Car

[Full Car Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/carCode.ino)

## Combined Sections