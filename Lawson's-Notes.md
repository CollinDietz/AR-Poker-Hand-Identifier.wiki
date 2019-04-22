# Developer Notes for Tyler Lawson

## Progress 04/20/19

* Since the last update, I have modified the 3D object placement function and duplicated it for another object which would be the label that includes the name of the hand present in the AR scene. It is functionally the same as the individual label function for each of the cards but the label for the name of the card hand is larger and is programmed to sit higher on the z axis above the cards and their individual labels. Also, I integrated Jacob Chen's hand evaluation algorithm. It creates a card object when information from the model is piped to in and a hand class made of 5 card objects are evaluated to determine the best hand available. From this I was able to implement the ".rawData" method included in Apple's API and grab the string value of the hand determined to be the best available from the cards in the scene. As with the individual card labels, I take in that string and create a 3D text object for Augmented Reality. However, the differences include not adding animation, the color is not dynamically applied, and the origin around which the label is centered is not produced my the determination of our machine learning model, but is determined by centering it on the labels already placed in scene to make it more aesthetically pleasing. For testing purposes, I programmed a hand of cards and the current project can determine that hand, which was a full house, and display a 3D "FullHouse" in the AR scene. Also, because of the design of the hand evaluation algorithm, it pipes out text for a few of our edge cases that result in errors. These include, too few cards, too many cards, and cards that aren't recognized as poker cards. These error cases function the same as any other label where text is returned by the hand evaluation algorithm and placed into the scene as a 3D object in the augmented reality scene. This makes it easier for users, because feedback is provided in a manner that resembles everything else they have seen in our app, it is easy to read, and it is real time feedback so that error can be addressed if it is the fault of the user.   
* I have also had a hand in the process of integrating our model in the current functioning app, while we have a model currently working separate of the rest of the app, it is only capable of outputting 2D text over the cards it recognizes. My challenges have been figuring out how to grab the text and the X,Y coordinates used in 2D labels and use them to create the 3D labels we want. The issues I have encountered are the coordinates are not easily accessible in the current set up of the standalone model app, also from what I can tell they will need to be "normalized" as the coordinate system used by the model of a 2D image is based on pixels and the coordinate system used by the augmented reality scene kit is different from that and it also includes a Z direction. Our team decided that the implementation of Apple's plane detection method in their AR API would be able to help us with the Z direction because we just want to place the label on where the app determines is the surface of the card, which would handle the z direction for us. However, when attempting to implement plane detection there were integration issues that have yet to be solved. In the remaining days of our project I hope to figure out how to solve some of these integration issues and I believe our app will have most, if not all of the functionality we originally set out to implement. 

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

## Current Word Count as of 4/22/19 - 1,255