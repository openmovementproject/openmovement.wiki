# WAX3: A streaming 3-axis accelerometer#
![WAX9](https://raw.githubusercontent.com/digitalinteraction/openmovement/master/Docs/images/WAX3_no_logo_small.png)

***

### Abstract
The WAX3 is a wireless streaming accelerometer.On board there is a PIC18, IEEE802.15.4 radio, and ADXL345 accelerometer. A rechargeable Li-Polymer battery powers the device and is charged via a micro USB port (which is also used for mode setting via a CDC port). The WAX3 was designed with size and power in mind and was intended to be suitable for embedding into objects. 

While the WAX3 Tx and Rx hardware is the same, the firmware is different. The Tx can be set to transmit on "disturbance" (activity over a configurable threshold) or continuously. The Tx firmware supports a wide variety of transmit intervals, accelerometer sample rates and sensitivities, all of which are configurable over USB. The Tx intelligently enters a power save mode when undisturbed for a configurable period. The Rx firmware can be set to relay packets in binary or ASCII and a software library is available to relay received packets over UDP, OSC or COM. The Rx can handle multiple Tx's at once and there are 16 user selectable digital channels to avoid contention.   

### Videos
* [Getting to know the WAX3](https://www.youtube.com/watch?v=N1rlC-10VfI)
* [Exploring WAX3 data](https://www.youtube.com/watch?v=N1rlC-10VfI)
* [Changing WAX3 settings over serial port](https://www.youtube.com/watch?v=5wsR7MQ_Z48)

### Resources
* [Developer Guide (PDF)](https://github.com/digitalinteraction/openmovement/blob/master/Software/WAX3/WAX%20Developer%20Guide.pdf)
* [WAX3 Binary Software (Windows)](http://openmovement.googlecode.com/svn/downloads/WAX3/WAX3-Utils-Win-2.zip)

***

### Off The Shelf
If you are interested in just using this sensor, or seek support under commercial terms, our approved distributor is **[Axivity](www.axivity.com)**. Axivity is able to provide sensors from stock and can help with system integration and customisation of Open Movement.

***

### Selected Publications
Jonathan Hook, Sanne Verbaan, Abigail Durrant, Patrick Olivier, Peter Wright. _A Study of the Challenges Related to DIY Assistive Technology in the Context of Children with Disabilities_. Proceedings of DIS 2014p. 597-606

Paul Seedhouse, Anne Preston, Patrick Olivier, Philip Heslop, Thomas Ploetz, Madeline Balaam. _The French Digital Kitchen: implementing task-based language teaching beyond the classroom_. International Journal of Computer-Assisted Language Learning and Teaching3(1)p. 50-72

Stein, S., et al. _Combining Embedded Accelerometers with Computer Vision for Recognizing Food Preparation Activities._ 2013 ACM Conference on Ubiquitous Computing. ACM.

Paul Seedhouse, Saandia Ali, Daniel Jackson, Thomas Ploetz, Patrick Olivier. _Learning French in a digital kitchen_.
Proceedings of EUROCALL 2011

Jesse Hoey, Thomas Ploetz, Daniel Jackson, Andrew Monk, Cuong Pham, Patrick Olivier._Rapid specification and automated generation of prompting systems to assist people with dementia_. Pervasive and Mobile Computing7(3)p. 299-218

Altavilla, Alessandro, Baptiste Caramiaux, and Atau Tanaka _Towards Gestural Sonic Affordances._ New Interfaces for Musical Expression (NIME 2013) pp. 61-64.

Clare J. Hooper, Anne Preston, Madeline Balaam, Paul Seedhouse, Daniel Jackson, Cuong Pham, Cassim Ladha, Karim Ladha, Thomas Ploetz, Patrick Olivier. _The French Kitchen: task-based learning in an instrumented kitchen_. Proceedings of UbiComp 2012p. 193-202

Thomas Ploetz, Cuong Pham, Patrick Olivier. _Who is cooking? Sensor-based actor identification in the kitchen_.
Pervasive 2011 Workshop on Frontiers in Activity Recognition using Pervasive Sensing
