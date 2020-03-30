# List of Meetings 

[20200318](https://github.com/MakerBay/Coral_Reef_Mapping_Drone/wiki/Meetings-archive#20200318-diy-droners-1)
bal bla bkjasnfjk;;
[20200325](https://github.com/MakerBay/Coral_Reef_Mapping_Drone/wiki/Meetings-archive#20200325-diy-droners--2)

# 20200318 DIY Droners #1 

Time: 20200318
Place: Makerbay Tsuen Wan and Google Hangout
People:
Michael O’Brien #Industrial Design
Sidhant #AI #Robotics
Anders #Design
Brad O’Dell #Art #Fish #Tank #Education
Abbas #Mechanical #Engineering
Kwok Wah #Facebook #Coding #Marketing #Solution Engineer #advertising #Hobbyist
Adel AKLOUL #security
Philippe COUTURE #Architect #Filmmaker #ECOSquared.org
Table of contents

Discussion
Why not making it another platform
Android-powered?


Pixhawk-powered?


Raspberry-Powered? 



Pricing
Start expensive with high-end applications
CTD

Architecture
Only surface?
ROV conversion?
Questions and Comments from Group

Philipe: Comments 
proving to the community that the fish communities ARE still there
Baseline surveys in amount of fish colonies in reefs 
Fish are moving and counting fish is variable 
Laser quadrant would help count the fish
Laser would be in the photo and that's no problem according to Philipe 

H: 
Q: Can you make everything smaller ? 
A: With SEED manufacturing we will - see link : https://www.seeedstudio.com/

Anders: 
Lots of discussion on what the drone needs to be ? 
Then the technical aspects to reach the goals. 
3  levels of 
Define what it needs to be 
Recruitment of the team of experts 
 Develop it 


Philipe: 
AI of the coral is not as useful as the AI features for identifying the fish 
Define the different use cases 
Keep one focus and try and try and meet to meet one of the requirements 

Adel: 
Think about the end user and the marketing of this product 

Michael to create a common google doc: and the everyone inputs their ideas for user scenario for what it needs to be 
Then we find the common points for what it needs to be and what it needs to be done
Please scroll to the end of this document for this section

H: 
Suggests to develop and or refine a goal, this will help the whole process and organisation. 

Note for Sanjeew: 
Sanjeew and or our AI team, is it possible to write a piece of software that views a picture of a reef from above, I.e a bunch of corals overlapping and the AI separate the coral into individual components? 

Issues

Camera 
Getting the camera that we need and testing with it
Camera: large image sensor, integratable, and affordable (This is hard to find) 
Go pro: we have used this but its closed the doors 
Arducam: large megapixel, with Auto focus
Define the minimum requirements with a coral photographer, philippe is a diver and says any camera can do it
Q: Why do you need real time info in the image? 
We can take pictures on a any normal camera and then do post processing: 

Q: How do you calibrate the camera? 
Some sort of chart that you put in front the camera to calibrate the color of the coral 
The chart needs to be in the water, outside of the tube 
Attach the laser to the boat to help with calibration 

We need to use DIY Droners to help us look for said camera ? 
Any one with any contacts to manufacturers ? Canon, Go pro, panasonic, sony, Leica etc
Documentation
Github
https://github.com/MakerBay/Coral_Reef_Mapping_Drone


DIY Droners #1 Meet up slide show 
https://docs.google.com/presentation/d/1j4I_Rg5wkQaXkAAQc53EmIh80ZOjIIcQ9Yx8rvPSJEM/edit#slide=id.g818da5978f_0_101






# 20200325 DIY Droners  #2 

## Background
**Video archive** on Youtube: [https://youtu.be/q78I1be_ZmQ](https://youtu.be/q78I1be_ZmQ)

**Date**: 23.3.2020 | **Time**: 7 pm | **Place**: Makerbay Tsuen Wan and Google Hangout

**People**:
* Michael O’Brien #Industrial Design
* Adel AKLOUL #cyber security
* Cesar # maker #a million other things
* Felix # maker 
* Davide # robotics
* Mathew cua # hard core droner 
* Ming THS # teaching
* Jacques # interdisciplinarity

## RoadMap

### Statements: 
- **Goal**: we map coral reefs + collect metadata
- **Subject**: we focus on shallow water coral reef <10m depth
- **Price**: we want to make it affordable enough <1500 USD
- **Usability**: deployable from the beach with an autonomy >90 minutes
- **Target users**: ocean scientist, citizen scientist, coastal community, Marine protected area manager


We want to create an easy workflow for non professionals, to deploy and collect data: 
[Dronedeploy concept](https://www.youtube.com/watch?v=aYIgTmcmRZE) is perfect, but in practice it crashes bad.

## HARDWARE
### Stages of development
**Functionnal**

1. It floats, it's waterproof
2. It moves! Radio-Controlled boat
3. It has a high battery autonomy (> 90 min)
4. It can be programmed! Ardupilot-controlled boat

**Imaging**
1. It sees (and record on an SD card)! It's got a camera on board
2. it sees IN REAL TIME (see what I see underwater from the shore / from the deployment boat)

**Monitoring**
1. It can collect environmental data (temperature , pH, salinity, oxygen, luminosity, sonar, turbidity)
2. It can collect depth-dependent environmental data (temperature , pH, salinity, oxygen, luminosity, sonar, turbidity)
3. It can collect samples

### Priority
Repeatability (it can come back to the same location)


## SOFTWARE

### Coral monitoring AI development
**Goals**:
1. Recognise a feature VS No feature
2. Classify rock, sand, coral, fish, ghost net, seaweed
3. Identify the coral family (from shape & colour)
4. Identify the coral genus (from shape & colour)
5. Identify the coral specie (from shape & colour)
5. Evaluate the coral health (from colour)
6. Statistics of coral coverage, growth, health, biodiversity

**Development steps**
- Get a lot of pictures of coral snorkeling
- Build a database
- Label the pictures for the AI to be trained
- Train the AI

### Software functions
**2D Mapping**: Photogrammetry, 2D photo into map tiles
* Create a map of Coral Reefs
* Identify corals
* Evaluate the health of the reefs
* Discover new reefs
* Monitor and patrol to protect Reefs

**3D Map**: photogrammetry, 2D photo into point cloud, and point cloud into 3D model

**Integration **: multiple agents "Swarm"  collaborating
