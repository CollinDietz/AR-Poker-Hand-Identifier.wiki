
# 1/25/19 First Meeting

**Q**: Full description of functionality

**A**: Scanning poker cards ->  5 Cards, tell us what hand (tech demo). Okay with small case, what can we pull off in the end. Looking at advancement of the tech, now vs future. Pitfalls, gotchas, issues, development speed are what is really being evaluated with the project. Don't forget to have fun. <br><br>

**Q**: iOS? Android? Both?

**A**: Either, we  can pick. Probably going to do iOS <br><br>

**Q**: Minimum Viable Product

**A**: Take pics of 5 cards, give best hand <br><br>

**Q** : Best way to keep contact (i.e. Use a slack with us?)

**A**: Anything works, email within 24 hours. Okay with Slack. Meetings in the 3pm-5pm range are ideal. <br><br>

**Q**: Min speed (reaction time)? Desired speed?

**A**: N/A. Do what you can <br><br>

**Q**: Any technologies to avoid?

**A**: Nope. No legal review since its not commercial <br><br>


# Notes

CoreML+Arkit (iOS) is a good set of tools to use

Already done previous semester

Make sure base tier stuff is geared for the problem, could bail AR for just straight ML

Previous team scanned every card then show hand.

Can mount fixed angle and lay cards out (like poker cam). Okay to use green felt

Make train data simple (don't have to do a  whole ton of angles, can use constant background, green felt)

**POKER CAM VIEW**

Challenges are important (i.e. what client really wants). How would it scale functionally. Really mostly looking at the capabilities of the tech.

Figure out how to look at all 5 cards and split. ML has issues picking all five out, can ID poker, but not the hand

End of April/beginning of may client will be out of country

# First Standup

Last week:
* Met with customer (notes above)
* Made Repo

This Week:
* PR for default app under review
* PR for continuous Integration (Travis-Ci) up and working, need to extend for multiple phones
* Worked on requirements doc

Roadblocks:
* N/A


# 2/5 Meeting

Since Last Time:
Merged in Travis CI and Default app. Added Travis Slack notifications. Set up board more, added labels. Worked with storms to figure out how to deploy to phone. Discovered issues with certificates, made an apple id to sync them all (untested). Learned we can't use test flight without paying.

Action Items

* Overall timeline
* Sprint Goals
* Class assignments
* Update Patrick
* Make sure everyone can deploy

<br><br><br>
Notes:
- Storms is having a really hard time getting CUDA up and running in the linux subsystem, says the installer is broke. Training is insanely slow without essentially not worthwhile
- Abandoned using the subsystem, moving to just install linux, Storms says he's getting weird errors while installing ubuntu, which should be pretty easy
- Worked with Storms last night, got linux installed, the issue was the USB he was using to install, not sure why, but its installed on his PC with the ssd and the graphics card. Got CUDA installed as well, took a bit of time but training is working pretty well at this point. Running overnight to see what we get
- The training worked great! We have a yolo model that is making pretty reliable guesses at cards, definitely not perfect, but should get us off the ground. Storms is going to look at converting it to a CoreML model
- Storms was having issues converting, the repo that we had planned on using doesn’t seem to be as simple to use as we previously thought, gonna take a crack at it myself
- Looks like the repos are out of date, we can move to Keras, but we can't translate that Keras model to CoreML, our best guess is that the YOLO framework is using an unsupported layer. We're seeing a lot of stuff that the tinyYolov3 model should work as a starting point. Going to retrain and then see if we can convert
- Got the tiny yolo model trained, and its making good guesses. We can "convert" it to CoreML, but the output doesn't seem to be logically what we'd expect (arrays of matrices with all floats, 120+ items long). Nothing that seems logically to be a class or an X Y position. The model definitely works after converting to Keras, but that's easy to check because it places the guess boxes for us. CoreMl is a bit trickier
- Tried to do a swap out of our model for a prebuilt tiny-yolo app, didn't end up being as easy as changing the model file, and even with all the changes to the code to make it compile, its not doing anything when showing a card in the ar view. Kind of stumped at this point, it's going to take a lot of effort to understand the output from YOLO to make sure the conversion has worked.
-  Storms is suggesting changing to a new model framework, Turi Create. It seems to be designed specifically for object recognition and for being converted to and run on Apple hardware. Seems like it may be a bit of a pain to change gears to use the new setup but Storms is going to give it a go.
- Storms got a Turi Create model running and loaded onto a demo app. The output is all over the place, and isn't in line with the cards themselves positionally, but its making correct guessed on rank and suit. Going to need a bit of work to make the labels stable and in the right positions, but should be possible to move from that to using the AR object placement code that Tyler wrote
- Storms thinks if he trains on smaller images the model may work better, so he's going to make one. I'm going to keep working on conversion and see if I can't get Yolo running.
- I'm relatively convinced the model conversion actually worked, and that we just have to process the output better, but that looks like it could be really complicated to figure out. That’s going to be my game plan for the last week.
- The new Turi Create model isn’t super awesome,  but it is better than the last one. Jacob is going to shrink again and regenerate, hopefully that will put us in a better ball park.

Word Count: 1062
