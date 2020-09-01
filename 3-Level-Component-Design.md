# Introduction

## Current documentation
* [AIDE Design a Unit Process](https://docs.google.com/presentation/d/1IN7FrOn898iQvagyljx975tX94lk1ey6PZFZoLCnCSc/edit?usp=sharing) provides an overview.
* The best code example is the [LFOM](https://cad.onshape.com/documents/c3a8ce032e33ebe875b9aab4/v/ddc5cc91d9a4b8c63141f120/e/48c823f30f1f8a2b9d8f2fdc). It is from the last version in which the LFOM BF worked to some degree (haven't had time to check why it regressed) See if you can look through the code (right click on feature and select 'switch to BF LFOM'). From there, you should be able to see where the [DPS](https://cad.onshape.com/documents/c3a8ce032e33ebe875b9aab4/v/ddc5cc91d9a4b8c63141f120/e/d75b2f7a41dde39791b154e8) is brought in as a PartStudio (`lin 7, LFOM::import(path : "d75b2f7a41dde39791b154e8", version : "578fe100d2fe99749456ad3c");`) . Then, in the DPS, you will see the HDF being brought in for the hydraulic calculations. Right click -> switch to... to get to the defining Feature Script. Even the LFOM, though data does pass through all three levels, could be substantially refined/documented. There is some documentation in the code.
* [Blog on 3 level design](https://docs.google.com/document/d/1LLFrAgDYZ7cDDP96nL8mXX9xI8fyoWXNmD0pfEztn1c/edit?usp=sharing)
* [Oliver's presentation on Feature Script](https://youtu.be/DXhkVb1ayJ0)
