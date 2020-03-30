# 20200318 DIY Droners #1 

[DIY Droners #1 ](https://drive.google.com/drive/folders/1RzidYemXdNN0AsHnaifDhQWgOZaRHhl_)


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
