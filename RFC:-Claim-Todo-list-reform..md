This is a proposed process for determining, communicating, and expiring claims. It is motivated by the following goals.

* (Goal A) Making it easier for making it easier for new developers to get in the driver seat of the utility of their choice.
* (Goal B) Making it easier for existing developers to know who to confer with to make sure they are not repeating work someone else is already doing
* (Goal C) Making it easier for users to see the development progress of different utilities at a glance - specifically which ones have the most features implemented (and what features are implemented) such that they could begin using it.

Proposed changes
==

Expire claims
===

1. Define timeout period(s) for a utility claim.
====
Once the pertinent timeout period expires, the claim to being the "driving developer" for a utility is considered expired. This advances Goal A by making it easier for new developers to get in the driver seat of the utility of their choice.

I suggest timeout periods, at a maximum of 
* 6 months if the user has not made any commits (including none in a fork) towards development of the utility.
* 12 months since the users' last commit (including those made in a fork) towards development of the utility.

2. If a developers' claim has expired, ping that developer inviting them to renew that claim within a standard duration.
====
This advances Goal A by making it easy for developers who lost track of the project to get back involved without judgment.

We could provide a boilerplate text for this purpose that is posted as a reply on the pertinent issue:
"Hi \@user, this is \@myname with the uutils project. You showed interest in developing a rust-language version of GNU {utilityname} before. Are you still interested? If so, please reply to this comment indicating so within the next {time} (by {date}) to renew your claim for being driving developer for this utility. Thank you!"

3. If a developer has not renewed their claim within the standard duration, the claim is considered open, and any related issues are closed.
====
This advances Goal A by making it possible for new users to immediately determine (by searching open issues) which feature-incomplete utilities are claimed and which are not, again making it easier for new developers to get in the driver seat of the utility of their choice.

If the developer has done some development in a fork they've made, a note can be made of this on the wiki.

2. Communicate claims
===

1. Instead of a To-do list in the main README, provide a table that indicates claimant and progress
====
e.g. an alphabetical table of utilities, whether there is a driving developer (and who it is), and how much development has been done on it.
