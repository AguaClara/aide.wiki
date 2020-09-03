# Introduction

The 3 Level Component Design is our method for creating intelligent engineered components. Each component is self-designing given the required inputs. These components can be assembled into a more complex system and can derive their inputs from higher level components. This intelligent component design process enables fully modular design.

Key Concept - that you can create a Feature that uses a Part Studio to design and place a component into . 

## Current documentation
* [AIDE Design a Unit Process](https://docs.google.com/presentation/d/1IN7FrOn898iQvagyljx975tX94lk1ey6PZFZoLCnCSc/edit?usp=sharing) provides an overview.
* The best code example is the [LFOM](https://cad.onshape.com/documents/c3a8ce032e33ebe875b9aab4/v/ddc5cc91d9a4b8c63141f120/e/48c823f30f1f8a2b9d8f2fdc). It is from the last version in which the LFOM BF worked to some degree (haven't had time to check why it regressed) See if you can look through the code (right click on feature and select 'switch to BF LFOM'). From there, you should be able to see where the [DPS](https://cad.onshape.com/documents/c3a8ce032e33ebe875b9aab4/v/ddc5cc91d9a4b8c63141f120/e/d75b2f7a41dde39791b154e8) is brought in as a PartStudio (`lin 7, LFOM::import(path : "d75b2f7a41dde39791b154e8", version : "578fe100d2fe99749456ad3c");`) . Then, in the DPS, you will see the HDF being brought in for the hydraulic calculations. Right click -> switch to... to get to the defining Feature Script. Even the LFOM, though data does pass through all three levels, could be substantially refined/documented. There is some documentation in the code.
* [Blog on 3 level design](https://docs.google.com/document/d/1LLFrAgDYZ7cDDP96nL8mXX9xI8fyoWXNmD0pfEztn1c/edit?usp=sharing)
* [Oliver's presentation on Feature Script](https://youtu.be/DXhkVb1ayJ0)
* [Variable Naming Guide](https://docs.google.com/spreadsheets/d/1F8l0Z-muOej5usYr5V7F7Ix3AdMe7ypSrZOkq8raFOI/edit#gid=182770079)

## Modular Design Example

### Goals

* Create a simple multilevel design that illustrates how the 3 Level Component Design can be used to create an integrated design. 
* Develop good code/cad techniques in a very simple system
* Learn how multiple layer systems can be assembled
* Develop an inlet water level datum that is used to ensure that components are placed at the correct elevation
* Start a lessons learned and best practices guide for this design process



Design a minimal water treatment plant that receives water from a mountain stream, passes it through an entrance tank with an LFOM and into a storage tank.

Design a simple Entrance Tank that receives water from an inlet pipe that will deliver 20 L/s of water from a stream that is located 100 m from the plant at an elevation 5 m above the maximum water level in the entrance tank, an LFOM designed for 20 L/s and that dumps the water into a storage tank. The storage tank is designed to have a maximum water depth of 2 m. The tank is square in plan view. The storage time in the tank is 1 hr at the design flow rate.

The Entrance tank has a residence time of 2 minutes.
The storage tank has a residence time of 1 hr.
Create a smart tank that has residence time, flow rate, and depth as inputs. Use the smart tank to design both the entrance tank and the storage tank
Create a smart pipeline that has flow rate, length, temperature, and head loss as inputs.

Connect the LFOM to an elbow so it can exit the Entrance tank and dump its water into the storage tank.

The plant has the following hierarchy of components
* pipeline
* Entrance tank
  * LFOM
  * elbow
* Storage tank
