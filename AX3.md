# AX3 3-axis logging accelerometer & AX6 6-axis logging accelerometer and gyroscope

![AX3 in puck with band](https://raw.githubusercontent.com/digitalinteraction/openmovement/master/Docs/images/AX3_band.jpg)

<!-- ![AX3](https://raw.githubusercontent.com/digitalinteraction/openmovement/master/Docs/images/AX3_no_logo_small.png) -->

***

The AX devices are open source, miniature logging sensors: the AX3 for accelerometer-only, and the AX6 for accelerometer and gyroscope.  The devices have onboard memory, a microcontroller, a MEMS sensor and a real-time clock (RTC). The AX devices were designed for a variety of applications ranging from clinical and health research to human movement science, and is now globally adopted for these applications

<!--
The AX sensors are based on a 16-bit architecture using a PIC microcontroller. The firmware supports a serial based API (over USB port) and logs its data to an open format file (.CWA continuous wave accelerometry). Each file supports the ability to add metadata, record device configurations as well as error detection and single bit error-correction. 
-->


### Getting Started

* FAQ: [AX FAQ](https://github.com/digitalinteraction/openmovement/blob/master/Docs/ax3/ax3-faq.md) for frequently asked questions
* Guide: [AX Quick Start Guide](https://github.com/digitalinteraction/openmovement/raw/master/Docs/ax3/AX3%20Quick%20start%20guide.pdf)
* Software: [AX-GUI Configuration and Processing Software](https://github.com/digitalinteraction/openmovement/wiki/AX3-GUI)

### Videos

* [Open Movement Videos](https://www.youtube.com/user/openmovementncl)

<!--
* [Walk around the AX3 hardware](https://www.youtube.com/watch?v=K-d7MJ0aN0w&list=PLC1bL6IftT9n4OTHR1XlHCsjc54-6bvpw&index=12)
* [Configuration of AX3](https://www.youtube.com/watch?v=PYQoa3U-xNI&index=9&list=PLC1bL6IftT9n4OTHR1XlHCsjc54-6bvpw)
* [Data capture using AX3](https://www.youtube.com/watch?v=aX1jCFBgqBo&index=3&list=PLC1bL6IftT9n4OTHR1XlHCsjc54-6bvpw)
* [Data download and conversion using AX3](https://www.youtube.com/watch?v=BZ7JzzOrifg&index=7&list=PLC1bL6IftT9n4OTHR1XlHCsjc54-6bvpw)
-->

### Resources
* [Configuration Manager (OM GUI)](https://github.com/digitalinteraction/openmovement/wiki/AX3-GUI)
* [Device API (Website)](http://digitalinteraction.github.io/openmovement/omapi/html/)
* [Physical Activity Analysis (Matlab Code)](https://github.com/digitalinteraction/openmovement/tree/master/Software/Analysis/Matlab)
* [AX Infant Fabric Band](https://github.com/digitalinteraction/openmovement/tree/master/Mechanical/AX3/AX3%20Fabric%20Band)

### Availability

AX3/AX6 open source devices are available from Open Movement [**Distributors**](Distributors).

***
### Case Studies
### UK Biobank
The UK Biobank is a major national health resource funded by the Medical Research Council, Welcome Trust, Scottish Government and Northwest Regional Development Agency. The organisation has the aim of improving the prevention, diagnosis and treatment of major life threatening diseases including cancer, heart disease, strokes, diabetes, arthritis, eye-disorders, depression and forms of dementia. The UK Biobank has a 500,000 strong cohort aged between 40-69 in 2006-2010. The cohort was recruited from all over the UK and from no particular socio-economic background. From this cohort, the UK Biobank has collected biological samples including blood, saliva and urine. They are also actively tracking participants’ health over the study period.

In 2012 the UK Biobank committee decided to add longitudinal physical activity to the data collected from its participants. They chose to use the AX3 OpenMovement device (supplied on a commercial basis by [Axivity](http://www.axivity.com)). The devices were to collect 7-day data from the wrist of each participant and they used the AX3 API to develop their own study management system. The UK Biobank favoured the device over the others as it truly provides RAW un-filtered actigraphy data, is a fully well-documented open source product, is postal-friendly and is value for money. The data collection on the first 100K participants is scheduled to finish in Q2 2015.

**External Links**
* [Biobank site](http://www.ukbiobank.ac.uk/physical-activity-monitor/)
* [Dr Tim Peakman discussing the Data](https://www.youtube.com/watch?v=7JxwqcCu-DY&feature=youtu.be)
* [Showcase Data](http://biobank.ctsu.ox.ac.uk/crystal/field.cgi?id=90001)

***

### ClimbAX: Rock Climbing Skill Assessment
The sport of climbing is increasing in popularity and is enjoyed as a recreational activity across the globe. In 2013 it was considered for Olympic inclusion and in 2014 was demonstrated to the Paralympic Committee. 

There are several categories of climbing; each with their own set of ethics, equipment types and focus. General speaking through, climbing involves traversing a wall (man-made or natural) using elements of agility, strength and balance. Each of these attributes can be trained and thus regimes and schemes exist to do so.

ClimbAX was a project to investigate the feasibility of using wrist worn accelerometers to measure and quantify movement types that are specific to climbing. The project used 2 AX3 devices (one on each hand) to capture data, and a set of purposefully developed algorithms. 

The work of ClimbAX was presented at the International Conference on Pervasive and Ubiquitous Computing in Zurich 2013.

**Links**
* [ClimbAX Web page](http://www.climbax.co.uk)
* [NewScientist Write-up](http://www.newscientist.com/article/dn24204-wristband-monitors-your-rockclimbing-prowess.html#.VHW-TJOsXiI)
* [Mashable](http://mashable.com/2014/01/20/climbax-smart-wristbands-climbing/)

**Paper**
* [Ladha, C., et al. ClimbAX: Skill Assessment for Climbing Enthusiasts. 2013 ACM Conference on Ubiquitous Computing.](https://di.ncl.ac.uk/publications/Ladha-et-al.-2013-ClimbAX-Skill-Assessment-for-Climbing-Enthusiasts.pdf)

***

### DogsLife: Behaviour Recognition in Dogs
Dogs have lived alongside humans for thousands of years and are often considered to be "man’s best friend". In modern day society, dogs play a variety of roles from assisting people, locating dangerous or prohibited items, but the largest population of pooch's are companion animals. 

With today’s technology, a variety of products exist to help people track their own health; fit-bit's, fuel bands, Garmins etc. There also exists a large body of work that attempt to give granular predictions of various behaviours (for example Ploetz et al attempted to classify severe behaviour in autistic children [(link)](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCEQFjAA&url=http%3A%2F%2Fhomepages.cs.ncl.ac.uk%2Fpatrick.olivier%2Fproblem-behaviour.pdf&ei=BL11VIK4CePC7gb9kYAI&usg=AFQjCNFaX6rD9nmv92n4yy2IFl0psgC2uA&sig2=-SLJ7kaKmCm5KRQUNp35JQ&bvm=bv.80642063,d.ZGU)). DogsLife was an investigation to how well it was possible to give fine grained behaviour analysis of canine behaviours.

DogsLife utilised an AX3 device mounted on a regular dog collar. From the data, it was shown that with reasonable confidence a classification of 17 different activities could be made with relative precision. The concept was that once a prediction of the behaviour was made, change trends could be spotted and linked to health. 

**Links**
* [Guardian Write-up](http://www.guardian-series.co.uk/uk_national_news/10722746.Dog_s_mood_may_show_owner_needs_aid/?ref=rss)
* [Daily Mail](http://www.dailymail.co.uk/sciencetech/article-2449267/How-dogs-collar-help-save-masters-life-Device-indicate-elderly-owners-unwell.html)

**Paper**
* [Ladha, C., et al. Dog's Life: Wearable Activity Recognition for Dogs. 2013 ACM Conference on Ubiquitous Computing.](https://di.ncl.ac.uk/publications/Ladha-et-al.-2013-Dogs-Life-Wearable-Activity-Recognition-for-Dogs.pdf)

***

### Selected Publications
Godfrey A., et al. _Variation of sensor location to assess gait in younger and older adults._ 2014 IEEE Journal of Biomedical and Health Informatics.

Ladha, C., et al. _ClimbAX: Skill Assessment for Climbing Enthusiasts._ 2013 ACM Conference on Ubiquitous Computing.

Ladha, C., et al. _Dog's Life: Wearable Activity Recognition for Dogs._ 2013 ACM Conference on Ubiquitous Computing.

Godfrey A., et al. _Postural control during standing balance as a biomarker for healthy ageing._ 3rd International Conference on Ambulatory Monitoring of Physical Activity and Movement.

Del Din S., et al. _A comparison of commercial system to evaluate postural control during clinical testing._ 3rd International Conference on Ambulatory Monitoring of Physical Activity and Movement.

Del Din S., et al. _Variability of postural control with time in Parkinson's disease._ 3rd International Conference on Ambulatory Monitoring of Physical Activity and Movement.

Godfrey A., et al. _Measurement of sit-stand and stand-sit transitions using a tri-axial accelerometer on the lower back._ 3rd International Conference on Ambulatory Monitoring of Physical Activity and Movement.

Ladha, C., et al. _Shaker Table Validation Of OpenMovement Ax3 Accelerometer._ 3rd International Conference on Ambulatory Monitoring of Physical Activity and Movement.

Del Din S., et al. _Accelerometry based assessment of anti-parkinsonian medication on postural control._ 3rd International Conference on Ambulatory Monitoring of Physical Activity and Movement.

Khan, A. M. _Recognizing Physical Activities Using the Axivity Device._ Fifth International Conference on eHealth, Telemedicine, and Social Medicine (pp. 147-152).

Mirelman, A., et al. _V-TIME: a treadmill training program augmented by virtual reality to decrease fall risk in older adults: study design of a randomized controlled trial._ BMC Neurology, 2013 (pp. 15).

Ploetz, T., Hammerla, N.Y., Rozga, A., Reavis, A., Call, N., & Abowd, G. D. _Automatic assessment of problem behavior in individuals with developmental disabilities._ 2012 ACM Conference on Ubiquitous Computing (pp. 391-400). ACM.

Kendall, H., Ladha, C. _Accelerating insight into food safety practices._
8th International Social Science Methodology Conference of the International Sociological Association's Research Committee on Logic and Methodology in Sociology. Sydney, Australia 2011.

Hammerla, N., Thomas Ploetz, Peter Andras, and Patrick Olivier. _Assessing motor performance with PCA._ International Workshop on Frontiers in Activity Recognition using Pervasive Sensing, pp. 18-23. 2011.