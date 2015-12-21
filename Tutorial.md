

**The Accelerometer:**

Is a small device that measures the acceleration of the X,Y and Z axis. It can calculate the position and speed at which the accelerometer moves.


**The Sensor:**

The accelerometer works by connecting it to the Arduino. You the wire the power wire to the 5v, in this case it's the yellow wire and you wire the ground pin to the ground, which is the black wire onto the Arduino. Then the last three wires which will be used to measure the X,Y and Z axis into the analog pins so that the Arduino can read them.  

* Arduino Starting Code:

**//Start//**

 `const int analX = 1;`
`const int analY = 2;`
`const int analZ = 3;`

`int midlow = 310;`
`int midhigh = 390;`

`int sensorAverage = 0;`
`int averageRun = 5;`
`int currentAverage = 0;`

`int threshold = 10;`


`int value =0;`
`int output=0;`
`void setup() {`
  `// put your setup code here, to run once:`
`Serial.begin(9600);`


`}`

`void loop() {`
  `// put your main code here, to run repeatedly:`
`//int aX = analogRead(analX);`
`//int aY = analogRead(analY);`
`//int aZ = analogRead(analZ);`

`/*int X = map(aX, 0, 300, 0, 50);`
`int Y = map(aY, 0, 300, 0, 50);`
`int Z = map(aZ, 0, 300, 0, 50);`
`*/`
 `/* Serial.print("Sensor X= " );`
  `Serial.println(aX);`
  `Serial.print("Sensor Y= " );`
  `Serial.println(aY);`
 `*/// Serial.print("Sensor Y= " );`
  `//Serial.println(aY);`
`//  Serial.print("Sensor Z= " );`
`//  Serial.println(aZ);`

  `for(int i=0; i<=averageRun; i++){`
    `int zAxis = analogRead(analZ);`
    `sensorAverage += zAxis;`
    `delay(10);`
  `}`

  `currentAverage = sensorAverage/(averageRun +1);`
  `sensorAverage = currentAverage;`

  `Serial.print("currentAverage: ");`
  `Serial.println(currentAverage);`

  `if(currentAverage > (currentAverage + threshold)){`
    `Serial.println("Step");`
  `}`
  
  `delay(100);`
`}`


**//End//**

*How It is integrated:

The sensor will be the main component in making the DigiQuest work. The game will revolve around counting the steps of the person holding the system as they walk. It will help progress the story and help make the digi grow and soon be able to take care of itself. When you have taken enough steps and made the right choices, it will be able to reach the end of the game. 
 
* Any Issues or quirks with the sensor:

Getting the step counter to actually count your steps and not just a vibration is pretty complicated to figure out. Sometimes it will count a step but it also counts a shift of movement in the Y-axis. Getting it precise will be a challenge but it is possible.

[Diagram](https://github.com/JenMen/Mtec2250/blob/master/AccelerometerDiagram_bb.jpg)

[Picture](https://github.com/JenMen/Mtec2250/blob/master/AccelerometerPic.jpg)



**Final Section:**
(I don't knwo why this section comes out in this lame grey block form. sorry.)

    **Documentation:**


             **-Intentions**


         1. The Digi quest is a little game device that allows you play a game that requires you to walk with it to progress the game. You carry it in your pocket and it will have 3 buttons on it. 1 was supposed to be the on/off button, 2nd and 3rd for other options such as selecting "yes" or "no", or selecting "fight" or "dont fight". So as you feed and fight with the digi, it will grow and become more bonded with you, which will have more chances of succeeding in battle.


         2. Once you reach a certain number of steps (here would be 100steps), you would make it to the end and depending on the bond, you would get a different ending.


            **-Problems**


         1. The main problems I had was with the accelerometer. The threshold was pretty challenging. I was only able to get the range for when it was idle, and was able to print the y-axis. Instead I used a button to count my steps and progress the game.


         2.Another problem I had was with the LCD screen, I had problems getting it to print out the way i wanted. There were some words that printed out on top of other things. 


         3. I also had a problem with uploading thing to git hub from my desktop repository, I made a video that shows what I was testing, when I try to commit it and sync it, it says it can't open because it needs an application to open it in github, so instead I will email it to you. 



             **-Conclusion**


          1. Other than all the other problems, I was able to give it an ending and was able to figure out the wiring of the arduino to the breadboard. I gotten a little better at the programming aspect and the resistors.



          2.  I also gotten better at 3D printing shapes and modeling things to make it convenient. I was able to 3D print a small "Device" to show how it would look like if it was real.