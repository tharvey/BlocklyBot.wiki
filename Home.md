<p style="text-align:center;"><img src="https://www.dropbox.com/s/4bzq18s515sey59/Cartoon_Robot.png?raw=1" width="500"></p>

Welcome to the BlocklyBot wiki!

BlocklyBot is an after school STEM robotics program designed for 5th and 6th grade students. The object of the course is to construct a '[Mobbob](http://www.cevinius.com/mobbob/)' Robot that can be programmed via the 'BlocklyBot' Android application.

# Syllabus:
The course is setup in the following sessions (one day a week, 1 hour each):
 1. Introduction to the Mobbob Robot and Administrative details.
 2. Computer Aided Drafting (CAD) project using Tinkercad to design a phone holder/clip for the robot that fits the students phone. Each student will individually design a simple part comprised of 3 geometric shapes to create a 'sleeve' that holds their phone attached to their robot.
 3. 3D Printing fundamentals and using an FDM printer to print the phone holder/clip that the student designed previously. We will examine and learn about a 3D printer and use one to print a part of the robot.
 4. Create a 'Bill of Materials' using Google Sheets to itemize the materials and cost of the Robot. Students will use a scale to weight the 3D printed parts and learn how to use a formula in the spreadsheet to calculate the cost of each item based on the cost of a spool of 3D printer 'filament'
 5. Assembly of the servo motors and 3D printed parts to construct the robot.
 6. Servo motor fundamentals and using 4 servos (2 hips and 2 feet) to instruct a biped robot to move forward/backward and turn right/left. Students will work in a group of 3 or 4 to examine the joints of the robot and come up with a simple list of instructions to make a specific movement.
 7. Following a wiring diagram and soldering wires to the micro controller. Students will learn to 'strip wires', 'tin wires', and 'solder wires' to connect the servo motors to the micro controller.
 8. Basic programming with Blockly. Students will learn how to use Blockly to control the robot in basic ways.
 9. Advanced programming with Blockly. Students will learn more advanced programming constructs such as loops and conditionals.

The bill of materials for the robot is less than $30:
 - $4 - Arduino Nano Micro-controller
 - $5 - HC-05 Bluetooth Master/Slave serial board
 - $10 - 5V 1A 2200mAH USB rechargeable battery
 - $8 - 4x 9G servos

An Android phone or tablet is required from the student for controlling the robot. The advantage of using a phone is that it can be mounted as the head/face of the robot vs a tablet which would likely be too heavy and large for the same purpose. However, the student can still use a phone or tablet detached from the robot but certain functions such as sound, speech, or voice commands will take place at the tablet instead of at the robot. The phone must support Bluetooth 2.0 (Bluetooth 4.0 if using a DFROBOT Bluno Beetle micro-controller).

The BlocklyBot application is open-source (meaning anyone can see the code, modify it, and build it themselves). The application is currently very basic, but will continue to be updated to provide new programming blocks that take advantage of the phone/tablet display, microphone, speaker, and front facing camera if available however these are not required to perform basic movement. An 'unlocked' (meaning no data plan) phone/tablet with wifi/bluetooth can be easily purchased from standard retailers such as Amazon, Newegg, Bestbuy, or Walmart among others for as little as $30. A word of warning though... you do get what you pay for - you might want to spend a bit more and get something more featurful (Samsung makes some nice kid-friendly 7" tablets for around $100). There is nothing technical that disallows porting the BlocklyBot application to iOS for use on iPhones - I just don't have the hardware, time, or desire.

A bluetooth 2.0 micro-controller solution comprised of a Arduino Nano plus an HC-05 bluetooth 2.0 controller was chosen in order to keep the requirements of the phone/tablet to a minimum spec. A cleaner solution (but adding another $10 in cost) is to use a more integrated micro-controller such as the DFROBOT Bluno Beetle featuring an smaller form-factor Arduino with an integrated Bluetooth 4.0 (Bluetooth Low Energy or BLE) controller which makes for a smaller footprint, less hardware complexity, and less wiring.

Images:
* Foot & Leg unassembled:<br>
<img src="https://www.dropbox.com/s/dzhoi7rv1tiopq2/IMG_20160824_180541.jpg?raw=1" alt="Foot & Leg unassembled" width="300">
* All parts unassembled:<br>
<img src="https://www.dropbox.com/s/fo2q19hh3bzm3c5/IMG_20160824_194613.jpg?raw=1" alt="All parts unassembled" width="300">
* Foot & Leg attached with servo:<br>
<img src="https://www.dropbox.com/s/g6nuyobl1kqtoqr/IMG_20160824_180355.jpg?raw=1" alt="Foot & Leg attached with servo" width="300">
* Pair of feet+leg ready for hip attachment:<br>
<img src="https://www.dropbox.com/sc/3x4y24sutlhk0sq/AACT2zfXsRmgUp6rINvkwkWxa?raw=1" alt="Pair of feet+leg ready for hip attachment"width="300">
* hip base + servos + hip top:<br>
<img src="https://www.dropbox.com/s/hxhvstbe60wqhqk/IMG_20160824_180316.jpg?raw=1" alt="hip base + servos + hip top" width="300">
* assembled body:<br>
<img src="https://www.dropbox.com/s/wyo3o9cp3qe78dr/IMG_20160824_180200.jpg?raw=1" alt="Assembled body" width="300">
* fully assembled and running BlocklyBot app:<br>
<img src="https://www.dropbox.com/s/uqjg3lfg39ar5m9/IMG_20160824_195003.jpg?raw=1" alt="Assembled body" width="300">

Videos:
* [![Video](https://img.youtube.com/vi/TsB-n7o-ass/0.jpg)](https://www.youtube.com/watch?v=TsB-n7o-ass)

Frequently Asked Questions:
* what specs does a phone/tablet need for BlocklyBot?
 - Android OS (not a technical issue but I don't have time/resources to write an iOS version of the app to work on iPhones/iPads or to support Windows mobile OS). The app is currently compatible with Android 4.1 (Jellybean) and newer but I will probably be able to make it compatible with even older devices back to Android 3.0 (Honeycomb)
 - Bluetooth (any version is necessary if using an Arduino+HC05 which is what we are using in our class; if you are following along on your own and using a Bluno Beetle you need Bluetooth 4.0)
 - Wifi (makes it easier to update the application and load/save workspaces to the cloud)
 - Speakers - not specifically required but necessary for robot speech, and sound output
 - Microphone - not specifically required but necessary for robot voice commands, and listening for sound events
* can you use a Computer instead of a phone/tablet?
 - Not currently, but an upcoming OS release for Chrome OS should allow Android apps to run on Chrome OS
* do you have recommendations for a compatible Android device?
 - There are $40 devices all the way up to $500+. In general the $40 versions are pretty cheap and you want to look at the specs carefully. In general you can get a lot more bang for your buck with a tablet than a phone. I will likely point to a few 'good deals' I see soon. 
* do you recommend a phone or a tablet?
 - A tablet provides more visual workspace for coding but may be too large/heavy to physically mount to the robot which means the robot will not have a 'face' and its eyes/ears/mouth/face will be located in the users hands instead of mounted on the robot as a 'head'.
 - A phone provides eyes/ears/mouth/face mounted physically on the robot as a 'head'. The workspace is small for writing code however I will likely write a browser based application that can be used to write code for the robot that the robot can sync with.
* can I do this at home on my own?
 - Absolutely! I'm also happy to answer any questions. My purpose in the course isn't to just 'build' the robot (that actually only takes about 30 minutes) but to teach the students STEM aspects and critical thinking
* is the robot a 'kit' that just easily goes together?
 - not at all: There will be holes to widen with a hand-held jewelers drill, maybe some rough edges on some of the 3D printed parts that need to be filed down, some wires to be cut/trimmed/stripped/and soldered, nuts-and-bolts/screws to be assembled, and perhaps some tinkering. We will even use double-stick tape in a few places because I'm all about teaching children that you can do an awful lot with duct-tape and bailing wire! (ok we won't use any bailing wire this time around!)
 - the BlocklyBot application is about using Blockly (and later Javascript) to program/control a robot, the course is about building a home-made robot and is less about programming.
* will students work individually or in a group environment?
 - certain aspects will be individual: each student will make their own robot and design a 3D printable part on a computer session
 - certain aspects will be in a group: they will work together in groups of 3 or 4 to share tools, help each other out, and to share/trade 3D printed parts from several colors


For more information contact:
Tim Harvey
harvey.tim@gmail.com