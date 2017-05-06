* [RF Transceivers](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#rf-transceivers)
* [Etch A Sketch](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#etch-a-sketch)
* [RC Car](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#rc-car)
* [Combined Sections](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained#combined-sections)

## RF Transceivers

[Full Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

To

```
RF24 radio(CE_RADIO, CSN_RADIO); //initialize the Radio

const byte masterAddress[5] = {'T','X','a','a','a'};
const byte slaveAddress[5] = {'R','x','A','A','A'};
````

```
  //RADIO SETUP
  radio.begin();
  radio.setDataRate(RF24_250KBPS);
  radio.setChannel(107);
  radio.setPALevel(RF24_PA_MIN);
  
  radio.openWritingPipe(slaveAddress);
  radio.openReadingPipe(1, masterAddress);
````

```
void send() {
  
  radio.stopListening();
  
  bool rslt;
  rslt = radio.write(&instructions, sizeof(instructions));
  radio.startListening();
}

````

```
void readData() {
  if (radio.available()) {
    
    //read the data and store it in doneSignal
    radio.read(&doneSignal, sizeof(doneSignal));
  }
}
````


## Etch A Sketch

[Full Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

## RC Car

## Combined Sections