## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Annie
* Brian
* Cary
* Joe
* Seth

## Attendees
- Joe Corall 
- Yamil Suarez 📝
- Annie Oelschlager
- Seth Shaw
- Adam Vessey
- Rosie Le Faive
- Cary Gordon 🪑
- Brian Gregg
- Josh d'Entremont


## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)
1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes



1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)


-- https://github.com/Islandora/controlled_access_terms/pull/152
Add views relationships. #152

Seth reviewed and Rosie made updates, will be merged later today. 


-- https://github.com/Islandora/islandora_mirador/pull/60
Implemented a solution to the issue with the state of the text overlay checkbox in the mirador settings not affecting the presence of the text overlay #60

Joe commented, but he will look at it soem more.


-- https://github.com/Islandora/islandora/pull/1092
DGI9-221 / DGI9-222 : Fix warnings on initial derivative uploads #1092

Needs a review.

Joe is rying to get it to work locally, needs more testing.

-- https://github.com/Islandora/documentation/pull/2381
Bump urllib3 from 2.5.0 to 2.6.0 #2381

Yamil looked at the preview branch https://islandora.github.io/documentation/pr-preview/pr-2381/
and Joe merged it.

-- https://github.com/Islandora/Crayfish/pull/188
Remove derivative microservices #188

This was incorrectly left as stale and needs more review. There was a conflict with the README, and joe will work on the conflicts.


-- https://github.com/Islandora/documentation/pull/2380
Add documentation for remotely-hosted media in Islandora #2380

Waiting on brandon to reply about sugegsted next steps.


-- https://github.com/Islandora/advanced_search/pull/78
added configuration option for collection search recursion #78

Waiting on Kyle review.


-- https://github.com/Islandora/controlled_access_terms/pull/150
Validate date intervals - start date must be before end date #150

Wairign for submitter to adjust code before merge.



1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)

-- https://github.com/Islandora/islandora_mirador/issues/59
issue for mirador PR above.


-- https://github.com/Islandora/controlled_access_terms/issues/151

This can be closed when related PR is merged.



-- https://github.com/Islandora/controlled_access_terms/issues/147
[USE CASE] Set default Relationship Type (only) for field #147

Issue may be closed if we document the workaround seth mentioned.




1. Review of [mailing list](https://groups.google.com/g/islandora) 


Nothing to discuss.

1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/223
Add mergepdf action #223


waiting on 2 PRs for isle site tempalte before this is meghed:
 https://github.com/Islandora-Devops/isle-site-template/pull/98


-- https://github.com/Islandora-Devops/isle-site-template/pull/98
Replace dev/prod profiles with compose override file #98

Joe is concerned about all of the changes this PR includes.
It would change how we use "profiles" in isle-site-tempalte.

We talked about maybe changing our not so orthodox way we use the "profiles" for isle-site-template.

WE agreed that this change woudl be good but we need to test in a new install and Josh can ty to test for an existing site.


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/212

Waiting on updates from submittter.


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/222
OAI-PMH: add node canonical URL to <dc:identifier> #222

Joe pinged the metadata group.

DPLA noticed that there were no "links back."

Very small change, and will wait for the metadata group to sign off on this.



1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)

-- https://github.com/Islandora-Devops/sandbox/issues/37
Action for hOCR not working #37


We thought an update for buildkit fixed this, but still affecting the sandbox.

Maybe Alan can look at it at some point.


-- https://github.com/Islandora-Devops/isle-buildkit/issues/479
Docker tags missing from docker hub #479

We are still sorting out what we want to do in the long term.
We are making copy of the images in github as a fallabck.

Here is a link to these back up copies in github, but most may not be able to pull these images by default to to permsisions.

https://github.com/Islandora-Devops/isle-buildkit/pkgs/container/base

https://github.com/Islandora-Devops/isle-buildkit/pkgs/container/base/versions?filters%5Bversion_type%5D=tagged


-- https://github.com/Islandora-Devops/isle-buildkit/issues/472
Get rid of overriding convention for environment variables. #472

Should we not prefix enviroment variables to make things clearer?

To Joe this is not a high priority.


--- https://github.com/Islandora-Devops/islandora_demo_objects/issues/14
"Talking Drupal" audio service file is corrupted. #14


This apparently primarily affects macos.


1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)


-- https://github.com/Islandora-Labs/rfds/pull/1
RFD-0000 - Enhanced Event Data for Derivative Microservices #1

Comments are still coming in. We can keep open.


-- https://github.com/Islandora-Labs/Islandora-Cookbook/pull/19
Create remote-media.md #19

It can be closed, there is a new PR that will handle this in the correct location.


1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)

Nothing to discuss.

1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


1. extra topics


Aubrey wants to collect topics for an end of the year newsletter.




