This is a proposed set of process changes for tracking, communicating, and expiring claims and encouraging developer retention through claims. If it is accepted, we have, among other benefits, something like this on main README.md:


## The goals of this proposal

* (Goal A) Making it easier for making it easier for new developers to get in the driver seat of the utility of their choice.
* (Goal B) Making it easier for existing developers to know who to confer with to make sure they are not repeating work someone else is already doing
* (Goal C) Use the claims system to incentivize would-be developers to stick around and do development

# Proposed changes

## Expire claims

#### Define timeout period(s) for a utility claim.

Once the pertinent timeout period expires, the claim to being the "driving developer" for a utility is considered expired. This advances Goal A by making it easier for new developers to get in the driver seat of the utility of their choice.

I suggest timeout periods, at a maximum of 
* 6 months if the user has not made any commits (including none in a fork) towards development of the utility.
* 12 months since the users' last commit (including those made in a fork) towards development of the utility.

#### If a developers' claim has expired, ping that developer inviting them to renew that claim within a standard duration.

This advances Goal A by making it easy for developers who lost track of the project to get back involved without judgment.

We could provide a boilerplate text for this purpose that is posted as a reply on the pertinent issue:
"Hi \@user, this is \@myname with the uutils project. You showed interest in developing a rust-language version of GNU {utilityname} before. Are you still interested? If so, please reply to this comment indicating so within the next {time} (by {date}) to renew your claim for being driving developer for this utility. Thank you!"

#### If a developer has not renewed their claim within the standard duration, the claim is considered open, and any related issues are closed.

This advances Goal A by making it possible for new users to immediately determine (by searching open issues) which feature-incomplete utilities are claimed and which are not, again making it easier for new developers to get in the driver seat of the utility of their choice.

If the developer has done some development in a fork they've made, a note can be made of this on the wiki.

## Track claims

#### Use a spreadsheet to track the time distance since a claimant's last contribution

To have correct knowledge about the current state of existing claims, it helps to have a spreadsheet. This is because it is impossible to see from issue last-update date alone when the user last took action in regard to a claim (e.g. they may have made pull requests or lots of development in their fork of coreutils). 

A spreadsheet would also allow for the automation of expiration calculations to quickly make visible which claim issues need notification for renewal, and which claims have expired entirely and should have their issue deleted.

## Communicate claims

#### Provide an automatically generated/generatable snapshot or export of this table (both claimed and currently unclaimed utilities) in lieu of the TODO list on README.md. 

We could provide, for example, a location of an image which is an automatically updated screenshot of a sheet on the spreadsheet.

In keeping with the purpose of the TODO section, we could also include a column on this table indicating roughly how feature complete each utility is.

## Encourage retention through claims

At least 75% of claimants never even get started on the work. That means 75% of the time someone has been interested in working on a utility, only to see someone else has reserved that, that other person is never going to develop it. 

It also means that there are developers who come to this project with the intent of doing development, but who never make the leap into actually doing it.

#### To claim a utility, a user must make a pull request on that utility that improves it (and state they want to claim it)

* Once a developer has made the first step of getting a pull request merged, doing it again will seem normal and not be so intimidating.
* Filters out claimants who will not even make a minor pull request, preventing them from holding up someone else from taking the lead on development for months.
* Builds investment for claimants; once they have made that first commit, they feel like they are a part of the project and are doing good work on it.

Beneath the "Todo" table we could have text along the lines of "want to be the key developer for a utility? Just make a pull request improving that utility and say you'd like to be key developer! See the Contributing document for more details on how to do this"

Once a pull request like this has been received or merged, either the new developer gets to, or an existing developer does, make the "implement/maintain {utility}" issue notifying others of their status as current key developer/ maintainer on the utility.