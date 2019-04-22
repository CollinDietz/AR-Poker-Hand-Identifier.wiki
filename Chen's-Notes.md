# Developer Notes for Jia-Yi Chen
* **Developer Notebook Word Count as of April 22, 2019:** 2007

## Week 13: Apr 15 - Apr 19
**Notes**
* SDLC team meeting at 2:00PM on Wednesday, April 17, in the Science Library.
  * Discussed coding assignment
  * Discuss time to work on upcoming presentation
  * Discussed new ML model, Turi Create, and updates on its progress
* SDLC team meeting at 6:00PM on Wednesday, April 17, in the Science Library.
  * Worked on coding presentation
* Presentation U session at 11:30AM on Thursday, April 18, in FPAT
* Completed coding presentation

**Plans**
* Work on integration for app
* Work on final presentation

## Week 12: Apr 8 - Apr 12
**Notes**
* SDLC team meeting at 2:00PM on Tuesday, April 9, in the Science Library.
  * Discussed project updates
    * Storms: Worked with Tyler and finally got Linux installed and was able to train the ML model.
    * Dietz: Discussed possible solution to converting ML output into usable form and will work on it.
    * Lawson: Worked with Storms to install Linux and created initial 3D models for the AR scene. Is to work on plane identification.
    * Chen: Discussed work on developing the poker hand evaluation algorithm.
  * Discussed plans to work on upcoming Coding assignment.
  * Dietz mentioned being absent the upcoming weekend due to travel.
  * Main issue in integrating the ML model into the app.
* Finished developing the basic poker hand evaluation algorithm. Still needs app integration and testing.
  * Brief Description: Creates hand object in which card objects are stored, each containing a rank and suit value. With five cards in a hand, performs conditional check functions for each possible hand by high to low value starting with Royal Flush and ending with High Card, passing through a check if the hand meets its conditions. Is able to output the hand type.
* SCRUM Meeting with Jeff during class on Wednesday, April 10, to discuss project status.
  * Was able to complete the poker hand evaluation algorithm.
  * To work on integrating the app with other modules; waiting to see how ML output will be formatted and how to output into the AR scene.
  * Team mentioned ML training to be much quicker after running in Linux and being able to take advantage of graphics card processing power.
  * Jeff reminded Coding assignment due on Friday; class will be speaker with Chic-Fil-A.
* Added app integration and error cases to the poker hand evaluation algorithm.
  * Added two possible methods for taking in input from the ML, as single cards and as an array of multiple cards.
  * Error cases including having too many cards, too little cards, duplicate cards, and non-existent cards.
* Added unit testing for the poker hand evaluation algorithm to test all hand functions.
* SDLC team meeting sans Dietz at 2:00PM on Thursday, April 11, in the Science Library.
  * Discussed plans for upcoming presentations.
  * Discussed issues with converting ML output into usable format for app.
  * Worked on the Coding assignment.
  * Completed the Coding assignment but needed Dietz to check metrics.

**Plans**
* Work on the Coding presentation
* Integrate poker hand evaluation algorithm with other modules as needed to finish the app.

## Week 11: Apr 1 - Apr 5
**Notes**
* Did not attend team meeting due to having to take a makeup exam.
* Team mentioned still experiencing difficulties in training the ML model.
* SCRUM Meeting with Jeff during class on Wednesday, April 3, to discuss project status.
  * Still to work on poker hand evaluation algorithm.
  * Was unable to work on project due to attending a research conference the past weekend.
  * Storms mentioned attempting to use graphic card by messing with Nvidia drivers but did not succeed.
  * Team mentioned a possible solution to training the ML model issues was to train in Linux.
* Issue: Difficulties converting poker hand evaluation algorithm to Swift 4 due to a number of changes and many deprecated methods since Swift 2.
* Issue: Xcode 10 (current version) is only able to convert Swift 3 to Swift 4; Xcode 8 can convert from Swift 2 to Swift 3 but is deprecated.
* Discovered pseudocode for developing a poker hand evaluation algorithm to be used instead.

**Plans**
* Continue learning Swift 4.
* Develop poker hand evaluation algorithm using pseudocode rather than attempting to convert from another source.

## Week 10: Mar 25 - Mar 29
**Notes**
* No team meeting due to active work being done on the ML model. 
* SCRUM Meeting with Jeff during class on Friday, March 29, to discuss project status.
  * Still to work on poker hand evaluation algorithm.
  * Concerns with time management due to upcoming travel plans and work being done for other class projects.
  * Concerns with training the ML model as the current process is too slow due to being unable to utilize graphics card.

**Plans**
* Continue learning Swift 4.
* Work on interpreting the poker hand evaluation algorithm and converting it into usable code. 

## Week 9: Mar 18 - Mar 22
**Notes**
* No team meeting due to status updates through Slack.
* Most time spent attempting to understand idiosyncrasies in Swift 4.
* SCRUM Meeting with Jeff during class on Monday, March 18, to discuss project status.

**Plans**
* Continue learning Swift 4.
* Work on interpreting the poker hand evaluation algorithm and converting it into usable code.

## Week 8: Mar 11 - Mar 15
**Notes**
* No team meeting due to Spring Break.

**Plans**
* Work on interpreting the poker hand evaluation algorithm and converting it into usable code.

## Week 7: Mar 4 - Mar 8
**Notes**
* Completed Architecture presentation.
* Scheduled Presentation U session for Tuesday, March 5 at 2:30PM.
* SDLC team meeting at 2:00PM on Tuesday, March 5 in W.T. Young Library.
  * Discussed presentation plans for following Presentation U session.
  * Sprint #3: _Third Times The/A Charm_
    * Continuation of the last sprint
* Presented Architecture presentation at Presentation U.
* Revised Architecture presentation based on feedback from Presentation U session.
* Presented Architecture presentation in class.

**Plans**
* Work on interpreting the poker hand evaluation algorithm and converting it into usable code.

## Week 6: Feb 25 - Mar 1
**Notes**
* SDLC team meeting sans Dietz and Lawson at 1:45PM on Tuesday, February 26 in Whitehall.
  * Discussed Python script used to develop dataset as well as ways to optimize efficiency in running algorithm.
  * Consulted with Storms on a poker hand evaluation algorithm.
  * Discussed plans for upcoming Architecture document.
* Worked on and completed Architecture document for deadline.
* Copy edited Architecture document for style and consistency.
* Worked on Architecture presentation.
* Complete Team Member Evaluation Form.

**Plans**
* Complete Architecture presentation.
* Schedule Presentation U session.
* Work on interpreting the poker hand evaluation algorithm and converting it into usable code.

## Week 5: Feb 18 - Feb 22
**Notes**
* SDLC team meeting at 3:30PM on Tuesday, February 19 in the Innovation Center.
  * Stand-up meeting: Progress report for end of sprint #1
    * Dietz: Started initial Project Plan drafts.
    * Chen: Found a better algorithm coded in Swift 2 to use for the project.
    * Lawson: Worked on code for AR scene.
    * Storms: Continued building the dataset.
  * Sprint #2: _The Actual First Sprint_
    * Continuation of the last sprint
  * Decided to start new sprint continuing work from the previous due to lack of progress.
  * Decided to halt development to work on Project Plan.
  * Dietz assisted Storms in dataset obstacles. 
  * Discussed topics for upcoming SCRUM meeting with Jeff.
* Revised Ethics Essay.
* Worked on Requirements Specification document.
* Copy edited Project Plan documents for style and consistency.
* SCRUM Meeting with Jeff during class on Friday, February 22, to discuss project status.

**Plans**
* Work on interpreting the poker hand evaluation algorithm.
* Learn Swift 4 to be able to convert the algorithm into code usable for the app.

## Week 4: Feb 11 - Feb 15
**Notes**
* SDLC team meeting at 2:00PM on Tuesday, February 12 in the Science Library.
  * Stand-up meeting: Progress report for mid-sprint #1
    * Dietz: Finished app icon and loading screen.
    * Chen: Found an initial algorithm to use to identify poker hands given a set of cards.
    * Lawson: Found code for saving pictures from the AR scene.
    * Storms: Took pictures for dataset, used script to prepare images for ML.
  * Enabled git configurations for local repo.
* Deployed current version of app on phone.
* Completed draft of Ethics Essay.

**Plans**
* Work on Project Plan.
* Learn swift to convert poker hand evaluation algorithm into usable code.

## Week 3: Feb 4 - Feb 8
**Notes**
* SDLC team meeting at 2:00PM on Tuesday, February 5 in the Science Library.
  * Established biweekly sprint sessions.
  * Discussed next assignment, Project Plan, such as how to divide up work on it and when to work on it.
  * Talked about the current status of the project; ensured everyone was on the same page regarding next steps.
  * Discussed next update to Patrick.
  * Created an initial problem tree to break down the project into workable parts.
    * ML
    * Posthand
    * AR
  * Briefly discussed UI designs.
  * Sprint #1: _Somebody Message Patrick_
    * Looking into generating a poker card training dataset for the ML.
    * Develop a poker hand evaluation algorithm to calculate the different hands available from a set of given cards.
    * Work on being able to pipe image data from ARKit to be used in CoreML model.
    * Set up Travis CI to auto-upload stable releases to a common GoogleDrive/Dropbox for ease of access.
  * Discuss topics for upcoming SCRUM meeting with Jeff.
* SCRUM Meeting with Jeff during class on Wednesday, February 6, to discuss project status.

**Notes**
* Work on Project Plan based on rubric.
* Work on developing poker hand evaluation algorithm.

## Week 2: Jan 28 - Feb 1
**Complete**
* SDLC team meeting at 2:00PM on Tuesday, January 29 to discuss beginning steps for project, documentation platform, etc.
  * Collin gave a walkthrough on how to use a GitHub page for the project, e.g. structure, pull requests, requirements.
  * Discussed various add-ons to improve working experience on GitHub, e.g. ZenHub, Travis CI.
  * Established Tuesdays at 2:00PM as weekly meeting time.
  * Discussed topics for upcoming SCRUM meeting with Jeff.
  * Discussed plans for Requirements Elicitation/Use Case Modeling assignment.
* Completed Requirements document after seeking advice from Jeff on possible use cases.
* Did not meet with Jeff for SCRUM meeting due to class cancellation.

**Notes**
* Explore GitHub and its functions.

## Week 1: Jan 21 - Jan 25
**Notes**
* Met with the client, Patrick McDaniel from Lexmark, at 4:00PM on Friday, January 25 in the class room to discuss project details.
  * Project consists of developing an app that is able to scan five cards and determine whether any poker hand combinations are present.
  * The project is in anticipation of AR glasses to help those in need (e.g. elderly) solve printer issues at home using AR.
  * CoreML and ARKit, which are both available through Apple, would be helpful to use.
  * Our group only needs to focus on the iOS app, while the group from the other section will focus on Android.
  * Most of the project has been completed from the past semester's group, however, their app is only able to scan cards one-by-one.
    * Our app should be able to view all five cards.
  * Current progress is available on http://github.com/hanleyweng/CoreML-in-ARKit
  * If we're unable to combine APIs, sending data off to an outside ML app is a possibility.
  * Keep background consistent, such as the green of a poker table.
  * Focus on a set view above the cards looking down; do not worry about angles.
  * Poker type is standard five-card draw.
  * Anything is fair use since there will be no legal review.
  * Our end goal is a demo-able app.
  * Further discussion may include challenges and other applications beyond poker.
  * Past Android groups ran into problems with simulation.
  * Last semester's iOS group did most of their testing on the iPhone.
  * Client will be out of town at end of April through early May.
* Set up GitHub as main platform for project.
* Started developer notes on GitHub wiki.

**Plans**
* Look into apple gift card recognition.
* Meet with team to discuss next steps.