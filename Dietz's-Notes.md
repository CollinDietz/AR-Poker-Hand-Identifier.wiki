
# 1/25/19 First Meeting

**Q**: Full description of functionality

**A**: Scanning poker cards ->  5 Cards, tell us what hand (tech demo). Okay with small case, what can we pull off in the end. Looking at advancement of te tech, now vs future. Pitfalls, gotchas, issues, development speed are what is really being evaluated with the project. Don't forget to have fun. <br><br>

**Q**: iOS? Android? Both?

**A**: Either, we  can pick. Probably gonna do iOS <br><br>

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

Make sure base tier stuff is geared for the problem, could bail AR for just striaght ML

Previous team scaned every card then show hand.

Can mount fixed angle and lay cards out (like poker cam). Okay to use green felt

Make train data simple (don't have to do a  whole ton of angles, can use constant background, green felt)

**POKER CAM VIEW**

Challenges are important (i.e. what client really wants). How would it scale functionally. Really mostly looking at the capabilites of the tech.

Figure out how to look at all 5 cards and split. ML has issues picking all five out, can ID poker, but not the hand

End of april/beginning of may client will be out of country 

# First Standup

Last week:
* Met with customer (notes above)
* Made Repo

This Week:
* PR for default app under review
* PR for continous Integration (Travis-Ci) up and working, need to extend for multiple phones
* Worked on requirements doc

Roadblocks:
* N/A


# 2/5 Meeting

Things Done Since last time:
Merged in Travis CI and Default app. Added Travis Slack notifications. Set up board more, added labels. Worked with storms to figure out how to deploy to phone. Discovered issues with certificates, made an apple id to sync them all (untested). Learned we can't use test flight without paying. 

Action Items

* Overall timeline
* Sprint Goals
* Class assignments
* Update Patrick
* Make sure everyone can deploy
