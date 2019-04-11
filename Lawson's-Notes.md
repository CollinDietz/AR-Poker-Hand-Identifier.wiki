# Developer Notes for Tyler Lawson
## Team Meeting 04/08/19
Progress:
* Implemented Object placement in iOS and after some research, found a method in one of Apple's APIs that allowed for 3d object creation without the use of 3rd party software. I parameterized the object creation and can now accept x, y, and z coordinates for placement as well as take in a hand value and letter that designates suit. I then programmatically insert a unicode symbol for the desired suit and create a 3d object from that string to be displayed in the AR scene. However, after discussing with the team, we decided that the 2D image from the model would not suffice for providing coordinates for the 3D label placement, so I have been tasked with adding plane detection in the app which would provide us the Z coordinate while the model could provide us with the x and y coordinates.

## Team Meeting 04/05/19
Meeting:
* Collin, Jacob and I got together to solve the hardware issue of using Cuda for parallel processing on model creation. We were able to successfully get it up and running on Jacob's computer and the process has sped up considerably. I have also been tasked with using Blender, freeware, to make 3D objects that will eventually be our labels in the AR scene. 

## Team Meeting 04/03/19
Meeting:
* After our lates stand up meeting I diverted some effort into helping Jacob with installing a dual boot of Ubuntu such that he might be able to use Nvidia's Cuda software and run his model creation in parallel. The time crunch to generate this model is now starting to pose an issue. I have also offered my computer as a hardware solution since I have 2 graphics cards.

## Team Meeting 03/05/19
Meeting:
* Met for practice presentation of architecture assignment and started 3rd sprint. We agreed to continue on current goals and clean up the backlog of issues. 


## Team Meeting 02/26/19
Meeting:
* We didn't meet today, but agreed to continue work on current ticket items.

ToDo:
* Work on Architecture assignment and presentation. 
## Team Meeting 02/19/19
Meeting:
* Today was the last day of our first sprint, and not all items were completed.
* We discussed how to proceed and why items from first sprint were not finished.
* Began the second sprint and completed a more in depth schedule of entire project.

ToDo:
* Understand why I have a bug in image piping code
* Establish Story Points for completed schedule of future ticket items
* Complete design document and associated deliverables 

## Team Meeting 02/12/19
Meeting:
* We are in the middle of sprint so we discussed hurdles and progress on current ticket items for each teammate

ToDo:
* I will continue to make progress on piping image data from AR scene.

## Team meeting 02/05/19
Meeting:
* We established that a sprint is 2 weeks.
* Weekly meeting time to be on Tuesdays at 2pm.

Sprint Items:

* Generate poker card training data set
* Develop an algorithm to calculate hand-types from a list of cards present
* Be able to pipe image data from ARkit (to be used in coreML model)
* Have Travis CI auto-upload stable releases to a common googledrive/dropbox for easy access

ToDo:

* I will begin looking into piping images from ARkit

## Meeting with Client, Patrick from Lexmark
### Project Requirements
* We will be using the IOS environment for our app
  * This includes using ARkit and MLcore, APIs provided by Apple
* We need to create training data for the machine learning model
* We need to generalize the app for more than just poker cards potentially
* This app's main goal is a proof of concept for Lexmark and as such should have proper documentation for future development