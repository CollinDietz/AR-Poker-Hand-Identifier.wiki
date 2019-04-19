Initial meeting w/ Client 01/25/19:

Patrick McDaniel, Lexmark

Notes:
* We will be tasked with developing an IOS app with the primary function of recognizing poker hands from a live image of a poker environment 
* The overarching problem at hand is to marry two APIs - ARkit and coreML- to recognize individual poker cards, and subsequently hands)
* This is a recurring 499 project from Lexmark. The last IOS team was only able to develop partial functionality - recognizing individual cards
* We are to provide our own training data for coreML
* For Lexmark, this will act as a proof-of-concept project with potential application in the digital recognization of physical parts on their products
* We will need to consider the potential to expand beyond simply recognizing poker cards
* We will continue to communicate with Patrick via Slack or in further in-person meetings
------------------------------------------------------------------------------------------------------------------
Stand-up meeting 01/30/19

* Classes were cancelled university-wide today, so we are recording progress here rather than our scheduled meeting with Jeff
* Last Week:
* Met with Patrick from Lexmark to establish project goals, specifications, and future channels of communication
* This Week:
* We've established a project repository at https://github.com/CollinDietz/AR-Poker-Hand-Identifier
* We've met to discuss our initial thoughts including how we believe best to divide up labor
* Collin has implemented Travis CI into our GitHub for continuous integration and automated testing 
* Collin also integrated the ZenHub chrome plugin for easy online project management
* We also have an early build of the IOS app uploaded to the repository
* I have been familiarizing myself with GitHub and the two new technologies that Collin has included
* We will work together to complete the Requirements Elicitation/Use Case Modeling assignment due on 01/31/19
 Roadblocks:
* The project itself is pretty broad - it can be hard to decided where to dive in first
------------------------------------------------------------------------------------------------------------------
Team meeting 02/05/19

Things that we need to cover today:
* We need to start development. We have a functional app that begins to utilize ARkit, but to start development, we need to address HOW to move forward from there 
* Start brainstorming tasks that need to be completed, and in what order - so that we can populate the zenhub issue board for people to take on tasks
* Check canvas deadlines for class related assignments and see if we need to run anything by Patrick related to project requirements. We also need to update Patrick and get him the Github link
* Iron out details for next stand-up (tomorrow)

Meeting:
* Sprint length is 2 weeks
* Project plan assignment is due next Friday (02/15) - google doc started 

Sprint Items: 
1. Generate poker card training data set
2. Develop an algorithm to calculate hand-types from a list of cards present
3. Be able to pipe image data from ARkit (to be used in coreML model)
4. Have Travis CI auto-upload stable releases to a common googledrive/dropbox for easy access

------------------------------------------------------------------------------------------------------------------
Stand-up Meeting 02/06/19

------------------------------------------------------------------------------------------------------------------
Team Meeting 02/12/19
* Went over everyone's progress on the sprint
------------------------------------------------------------------------------------------------------------------
Team Meeting 02/19/19
* Closed sprint and discussed obstacles in the way of progress on current sprint items. 
* Hand-calculation algorithm by Chen is on the way. 
* Collin has finished updating icons. 
* Tyler nearly has functionality to save images from ar-camera. 
* I am close to being able to produce synthetic data
* Opted to stop progress on code and app-related tasks until we've completed the design document due Friday
* Opened new sprint titled: The Real First Sprint 
------------------------------------------------------------------------------------------------------------------
Stand-up Meeting 02/22/19
What I've been working on:
* Developing a script to generate a bunch of synthetic data of card hands to train the ML
Issues:
* I've been stuck on the auto detection of cards from image s.t. the script then gets the right location for the suit and number of card
What I will be doing:
* If I can't get past some bugs in the detection of cards, I'll manually crop cards to the same size s.t. number and suit are in same location in each image of card
------------------------------------------------------------------------------------------------------------------
Meeting w/ Collin 03/04/19
* Having recently finished the data-generation script, we now have capability to make as many 2 or 3 card synthetic images as we need to train
* Met with Collin to start looking into YOLO and how to train/ how much data we will need
------------------------------------------------------------------------------------------------------------------
Team meeting 03/05/19
* Met at Presentation U to finalize our Architecture presentation for tomorrow in class
* Ended sprint 2 and began sprint 3: Third Time's the/a Charm
------------------------------------------------------------------------------------------------------------------
03/05/19
* Ran script to convert image xml files to image text files for yolo training based on ------>

     https://github.com/geaxgx/playing-card-detection/blob/master/convert_voc_yolo.py

* Started training YOLO model based on ---> 

     https://pjreddie.com/darknet/yolo/

* Model training without graphics is REALLY slow. I looked into training with Nvidia CUDA and my graphics card, but found that the installer for the linux drivers was broken. We need to decide whether we want to train without a graphics card (slow), or try to get drivers and a development environment for a non-linux OS (with working drivers)
------------------------------------------------------------------------------------------------------------------

04/02/19
* Met with Collin today to test initially trained model. 

* Having read more on YOLO, I'm giving training another shot. I realized that I didn't correctly change the darknet/data/cards.names file (which contains class labels), so our first trained model saw images of frisbees instead of poker cards. I've also edited the darknet/cfg/yolo-cards.cfg (training configuration settings) according to this guide:

--> https://github.com/AlexeyAB/darknet/#how-to-train-to-detect-your-custom-objects

* Currently having an issues with the filter and classes variables in cfg causing a floating point error? Working with Collin right now to fix. EDIT: Fixed this by setting the filter variable to 171 (9/3 * (52+5) = 171) in each single [convolution] layer above each [yolo] layer.

* Looking into installing cuda again. EDIT: Still have not been able to get cuda working. I've removed all nvidia software, installed the .deb file, and added cuda to path (all according to this: 

--> https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html

  with no luck. Still can't get nvidia-smi to give any output other than "can't communicate with the Nvidia Driver..."

* Running on CPU still. Hoping to have a model trained which at least gives some probability to the correct classes by tomorrow.

------------------------------------------------------------------------------------------------------------------
04/03/19
* I asked Patrick if previous teams had any issues with long training times (I don't think it's likely that most people have access to expensive GPUs) and he said that he hadn't heard any problems from previous groups in that area. He also gave us a previous group's trained model. Looking into the model's meta data, we saw that they chose to use yolo-darknet to train as well. 

* Through reading Cuda and ubuntu forums, I think it's likely that Cuda isn't able to detect my GPU because I'm running Ubuntu in a linux subsystem. This means that Windows "owns" the GPU and won't give "ownership" to the subsystem for it to use.

------------------------------------------------------------------------------------------------------------------
04/04/19
* To get around the subsystem problem, I think an entire Linux install is the right option. Following this guide:

   --> https://itsfoss.com/install-ubuntu-1404-dual-boot-mode-windows-8-81-uefi/

* I'm going to try to install ubuntu alongside my Windows installation on my PC.

* Having issues with the install, getting this error : https://askubuntu.com/questions/65830/errno-5-input-output-error-when-trying-to-install

* Trying on Tyler's PC, getting an error pertaining to the /efi partition on the boot media

------------------------------------------------------------------------------------------------------------------
04/05/19
* Meeting with Tyler and Collin to try to get a working install of Ubuntu

* After swapping target drives and getting a different USB to flash the boot media onto, we have Ubuntu running on my PC. Cuda install went relatively smoothly and (finally) I have a system that can recognize my graphics card. Reinstalled darknet and reset the .cfg and .data files. Cloned our repo and generated a small number of images to test darknet training on.

* Training is now about 500x times faster. Ran the training for about 20 minutes to check output, and we made sure that the model is at least predicting correct classifiers. 

* I'm going to run the generate-data script overnight to generate 30,000 training images.

------------------------------------------------------------------------------------------------------------------
04/06/19
* Ended up generating 25000 2 card scenes and 25000 3 cards scenes to train on. 

* Having an issue where early iterations of the trained model aren't detecting ANYTHING, while even earlier iterations are detecting WAY too many cards, so hopefully training for longer cleans that up.

* After reading a fair bit online about the differences between pjreddie's darknet (https://github.com/pjreddie/darknet) and alexeyAB's fork (https://github.com/AlexeyAB/darknet), it seems that the latter is a bit more optimized, so Collin and I elected to go with that one for training instead. 

* After training for 1500 iterations on the forked darknet, the model is getting decent at detecting distinct cards and starting to wet its feet with labeling them correctly. Hoping that we start to see some real progress soon, otherwise I might look to change up the training parameters/configuration

* After not a lot of improvement between iterations 1500 and 2500, I'm going to start training again from iteration 1600 (i saved a weights file from this spot) with lowered learning rate from .001 to .0001. Letting it run overnight, will compare results in the morning.

* Also looked into generating 3D models for AR scene labeling. Downloaded blender and created a "6H" model to test placement tomorrow.

------------------------------------------------------------------------------------------------------------------
04/07/19
* After running all night, we're up to 4900 iterations. Average IoU is looking to be about .8 and loss is looking at about .35. It runs really, really well on our testing data, but I've downloaded some pictures from the internet and it doesn't seem to perform as well. Either way, we have time to improve on it - but I'd like to get it converted to keras and then CoreML format to put in the app to begin working around.

* After a lot of training and tinkering today, the model looks to be in a pretty good spot. I'm adding an an example prediction image to the zenhub issue for reference, but it seems to me that with some tinkering in the app, we can fix whatever detection issues remain (detecting two cards in the same spot, with different confidences)

![desk_poker](https://user-images.githubusercontent.com/15821115/55697053-b85eeb80-598d-11e9-85c7-78eb07ca8ef7.jpg)

------------------------------------------------------------------------------------------------------------------
*Lowered the training rate once again to .00005 and started training from iteration 3000 to see if that yields any further improvement

*Worked with Tyler to add the capability for us to place labels (3❤︎) at variable locations (x,y,z) in the ARkit view

------------------------------------------------------------------------------------------------------------------
04/09/19

* I'm thinking to take model item location output (x,y) and convert it to ARkit (x,y,z) we need to hold the phone level, so that x and y are flush with the surface, and use ARkit's surface detector to get z level. The after the label is placed, the user should be able to move the phone to different angles and the label will stay in the correct visual position. Otherwise, I think we'll have issues getting the label to appear in the correct visual location

Team meeting

* Outlined roles for the final few days of developement
* Collin and I really need to find a way to convert the model from yolo (whether it's tiny yolo or yolo v3) to keras (whether it's keras 1 or 2) to coreml 

We have a tiny yolo model converted to Keras using this repo:

  --> https://github.com/qqwweee/keras-yolo3

------------------------------------------------------------------------------------------------------------------
04/11/19
* Tyler, Chen and I got together to do the coding assignment.

* It's looking pretty bleak to be able to convert the keras model to coreml. I'm looking into using Turi create to generate a similar model that can certainly be converted to a coreml model. 

* The first thing I have to do it convert the labels for our images (xml files) into a list of dictionaries that can be read by the Turicreate module.
------------------------------------------------------------------------------------------------------------------
04/12/19
* Wrote a python script (python2.7, because TuriCreate is only compatible with python2) to take the output from generate-data.py (jpgs and xmls) and convert them into a format readable by turicreate (an SFrame). Our SFrame has two columns, images and annotations. I roughly followed this guide:
    -->https://apple.github.io/turicreate/docs/userguide/object_detection/

*Problems that I ran into: 
    - Turi Create relies on mxnet, which relies on certain versions of nvidia's cuda. The version 
      of cuda (8.0) that is required for mxnet (1.1.0) that is required for Turi Create (5.4?) is 
      not available without some workarounds on Ubuntu 18.04. I could not get the workarounds to 
      work to get Cuda 8.0 running on my version of Ubuntu, so I installed a fresh Ubuntu 16.04 
      (which cuda 8.0 is supported by) to my hard drive

    - Turi Create in Ubuntu 16.04 has its own host of compatibility issues. First of all, pip3, 
      the only version of pip that I found to work to install cv2 and tkinter (both of which are 
      necessary for my generate-data.py), is broken upon pip3 install -upgrade pip. I got around 
      this by generating data in my install of Ubuntu 18.04 on my other drive and moving the 
      files over. I also couldn't get Nvidia's most recent driver install via their run file to 
      work without getting this --> https://askubuntu.com/questions/149206/how-to-install-nvidia- run, so I used 
      linux's local driver updating system to update to the last driver released for 
      16.04. 
    - Putting our images and xml data into an SFrame (so that Turi Create can work with them), 
      looks to take about 45 minutes if we use all 50000 training images. It seems like Turi 
      Create sacrifices efficiency for usability 
  
------------------------------------------------------------------------------------------------------------------

4/14/19
* Trained a turi create model on 500 images for 7000 iterations. Took about 11 hours. Loss got down to about 1.7, which isn't great but isn't terrible. To test this model, I downloaded this xcode project --> https://developer.apple.com/documentation/vision/recognizing_objects_in_live_capture and have been using it as a template. Detection looks pretty poor, so I'm going to train another model.

* To train a better model, I'm generating slightly smaller images for quicker training, and I'm going to feed 4000 into the model for a similar number of iterations as before. Hopefully it can run overnight so we can look into getting a model in the app tomorrow. 

------------------------------------------------------------------------------------------------------------------
4/19/19
* Retrained a decent turi create model on 5000 images, still only hitting about 60 percent accuracy, but it works in the app. Going to spend the remaining time before the demo on integrating model outputs( x,y and type location of card detected) with Tyler's labeling function.

DEV NOTEBOOK WORD COUNT: 2322