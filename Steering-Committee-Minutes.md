Currently the steering committee meets informally at roughly 2-monthly intervals. This process will be further reviewed and formalised in the coming months.

# 2026-12-XX

## Agenda (please add items)
+ EGU27 RSE session submission (DW)

# 2026-11-02
## Attendees
+ David Wyld, BAS (DW)
+ Alejandro Coca-Castro, Turing (ACC)
+ Martin Rogers, BAS (MR)

## Agenda:
+ Plan announcement of RSMF funding and funded work (DW)
  + Mailing list
  + New releases
  + Community presence
  + Zenodo community
  + Grow steering committee
  + Plan under RSMF to grow and train community of maintainers
+ Potential pre-release of patchwise training feature as a release candidate (DW)
+ Slack community (DW)
+ Add more records to Zenodo community (DW)

## Review of previous actions
+ Email Tom Andersson re: RSMF (DW) - done.
+ Reply to Emily (MR).

## Minutes

### Upcoming meetings
+ MR attending insync meeting in November - will publicise DeepSensor.
  + Mailing list to be created beforehand to be advertised.
+ ACC attending GIANT meeting, will report on DeepSensor based work.

### Patchwise alpha release
+ DW suggests releasing as an alpha release or release candidate to make it easier for people to try out the feature.
+ New features like this require good  documentation for users to try out.
+ DW to look into hosting documentation with multiple versions

## Funding/BAS/Turing
+ represent BAS and Turing in funding section
+ represent the team and Tom too
+ DW to rewrite this section (maybe split funding and team sections)

### Slack
+ DW raised concerns about changes to slack client which hide inactive channels, logging into Turing slack workspace infrequently due to 2FA expiry causes deepsensor channel to be hidden. Should we move platform?
+ ACC: decide with the community :+1: 


### announcement
+ make a mailing list


### Citation
Reminder to cite the software when using in publications.

### actions
+ [x] Start a JISC mailing list (DW)
+ [ ] get more zenodo community outputs (DW & ACC)
+ [ ] Edit funding/team section of readme (DW)-PR open [deepsensor/pull/187](https://github.com/alan-turing-institute/deepsensor/pull/187)


# 2026-08-24
## Attendees
+ David Wyld, BAS (DW)
+ Alejandro Coca-Castro, Turing (ACC)
+ Martin Rogers, BAS (MR)

## Agenda:
+ SSI Public Announcement Details
+ RSMF start date needs to be confirmed with SSI
+ RSMF Plannning
+ ATI/BAS

# Minutes

## Research Software Maintenance Fund
+ For the record: we were successful in our grant proposal to the Institute for Research Software (formerly SSI)
+ Approved details for RSMF grant outcome.
+ ATI REG and BAS DIT to approve RSE assignment and timeline - DW: both approved Feb 27 start date - have updated IRS (prev. SSI)
+ DW to add proposal to Zenodo

## Actions following RSMF outcome
+ Mail out re: announcements and rebooting slack channel - tbd at next meeting.
+ Putting these minutes on the public github.

## Maintenance
+ Couple of pull requests opened on repo - DW/ACC to address.


## BAS/Turing Collab
+ DW to add mention of BAS in project readme to acknowledge BAS more clearly.
+ Committee too continue considering best place for repository moving forward as part of RSMF project in 2027.

## Antarctica InSync
40 nations doing antarctic research
centralised project for data collection, logistics, planning etc
working groups (EO, ocean dynamics, glacial systems, AI)
includes consideration on sensor placement
in-person workshop in Munich in November 18-19th, MR going

## Arctic Circle
+ ACC presenting using DeepSensor for GIANT
+ https://www.arcticcircle.org/assemblies

Next meeting: 28th September


# 2026-06-25

## Attendees
+ David Wyld, BAS (DW)
+ Alejandro Coca-Castro, Turing (ACC)
+ Martin Rogers, BAS (MR)

## Agenda/Minutes 
### SSI Research Software Maintenance Fund Reviews
+ Overwhelmingly positive,
+ Scoring is mostly above average,
+ Rebuttals open from today until next Tuesday 30th June,
+ DW to coordinate and submit rebuttal with input from co-applicants,
+ ACC suggests considering uploading proposal to Zenodo, DW in favour.

### Zenodo Community
+ ACC recommends creating a new Zenodo community to collect together archival outputs relating to deepsensor,
+ DW spontanteously created one at https://zenodo.org/communities/deepsensor/ with DW and ACC added as owners to begin with.

### Recent Issues raised on GitHub
+ Two recent issues raised by Great Lakes team on Github,
+ Keen to fix but might need MWE and example data,
+ DW to respond and coordinate, MR to run MWE if made available.

### Use of DeepSensor on ARIA Tipping Points programme
+ ACC: folks at Turing working on GIANT ARIA tipping points are working with DeepSensor and keen to contribute

### Multi-GPU Support
+ Turing haev been looking at adding Transformer NP and multi-GPU support.

### Next meeting
+ wait for RSMF outcome in July to organise.


# 2026-04-01

First meeting!
## Attendees
+ David Wyld, BAS (DW)
+ Alejandro Coca-Castro, Turing (ACC)
+ Martin Rogers, BAS (MR)

## Agenda/Minutes

### Funding

+ Expression of interest to Software Sustainability Institute Research Software Maintenance Fund Round 2 submitted, scores and reviews are back, relatively positive. DW has submitted a rebuttal to the negative comments.

### Code /Repo Maintenance
+ security/permissions review
	+ DW to review who still has admin access to repo, 
+ Branch protections
	+ Currently main branch is not protected
	+ DW to add some basic branch protections: 
+ Release to pypi
	+ Tom Andersson still has the PyPI credentials, not shared with anyone else as far as we know
	+ DW to chase up Tom re: sharing access to DeepSensor project on PyPI
	+ DW to try releasing through GitHub, should release to PyPI through the GitHub action.

### Community
+ Committee positions
	+ Should we add others to steering committee?
	+ Yes in future, for beginning keep small.
+ Community on slack
	+ Some concern that the MFA requirement and timed log out on the Turing slack channel could be limiting the ability of the community to communicate, i.e. it puts people off and they don't get round to logging in again.
	+ Reluctance to move the community, but committee will keep this under review.
	+ Aim to send out an email and start a mailing list (see below) to remind people to log back in.
+ Channel managers on slack
	+ Only community managers are Tom Andersson and Scott Hosking.
	+ ACC has added MR as a channel manager. DW can't be as isn't Turing-affiliated.
+ Mailing list
	+ Committee to start a mailing list.
	+ DW to look into platform to use.
	+ MR and ACC to gather list of recipients for announcement.

### Science
+ PhD student at Turing looking into Transformer NPs
	+ ACC to arrange for presentation.
+ Broad discussion around whether the structure of DeepSensor at present limits it to NPs only going forwards.

### Next meeting
+ DW to schedule for June
+ Next meeting agenda:
	+ Review actions from April meeting
