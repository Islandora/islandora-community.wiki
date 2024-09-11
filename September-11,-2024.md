## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don 🪑
* Seth
* Annie

## Attendees
- Annie Oelschlager (Chair)
- Alexander O'Neill (Notetaker)
- Don Richards
- Adam Vessey
- Josh Dentrement 
Seth Shaw
- Natkeeran
- Stephen Szanati
- Jordan Dukaart

* 

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+)
1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes

# Islandora PR Roundup

https://github.com/Islandora/islandora/pull/904


Add an "input args" parameter when defining derivative actions.  #904

Seth asking if this should be part of a 3.x release - if it doesn't break existing code then likely not.

This change will allow some parameters to ImageMagic in a different position required for some argument that can't be made with how it is currently invoked from Hypercube.



Will wait for another week for updates.



https://github.com/Islandora/islandora/pull/1053



Context condition for Parent node of node has term #1053

Author says PR needs more work.



https://github.com/Islandora/documentation/pull/2349

remove demo content instructions for site template #2349

There's currently documentation up that doesn't work.

Annie to merge.



## Islandora Issue round-up

https://github.com/Islandora/islandora/issues/1054

[FEATURE] Compatibility with Drupal 11 #1054
Anie asking if this was already started.

Sprint has been suggested but not scheduled.


https://github.com/Islandora/openseadragon/issues/63

Compatibility with Drupal 11 #63


Becasue the issue queues are closed, we are not getting automatic Drupal coder bot suggested fixes for Drupal 11 compatibility.



We can probably live without it if we jsut use the upgrade status module.



https://github.com/Islandora/documentation/issues/2302

Documentation needed for Islandora Site Template #2302

No discussion.


https://github.com/Islandora/alpaca/issues/93

heading level 1 2 items [BUG?] Reverse proxy with Alpaca #93

Annie asking if base paths might be conflicting.

Don suggesting it would be nice if error messages were more descriptive.

Problems arise trying to support Docker and non-Docker setups.

Don has been trying several different setups without success.



Don wondering if the disconnect on his stack might be at the load balancer level.


Annie mentions JWT tokens are supposed to be encrypted when they are sent.



https://github.com/Islandora/islandora_mirador/issues/51



## Islandora DevOps PR Roundup



https://github.com/Islandora-Devops/islandora-starter-site/pull/163

Solr hOCR Search

Need to look into failing test.



https://github.com/Islandora-Devops/isle-site-template/pull/64


switch back to using the install_site function #64

Josh mentions this means you can't properly set up a new site with site template.

Annie mentions there's an open issue to remove the Drush site install.



Annie mentions There's a workaround in ISLE-DC.

Josh noted that Nigel mentions putting it directly into the Dockerfile which might be a lot more work.,






Annie says OK to merge once tests pass.



https://github.com/Islandora-Devops/isle-site-template/pull/61

remove DNS instructions for solr, activemq, and blazegraph #61


Josh mentions Joe raises valid point that these services should not be exposed.

Josh: Is there ever a valid reason to allow the public to access these services like Solr and ActiveMQ and BlazeGraph?


Josh to look at pulling it out of the docker.


https://github.com/Islandora-Devops/isle-site-template/pull/60

change default fedora URL #60

For people who actually expose Fedora, the Fedora URL is likely wrong.

Seth mentions Gemini URLs are all over the place, it's on in the Sandbox.



Josh to close this PR and make a documentation one instead.



https://github.com/Islandora-Devops/isle-site-template/pull/59


remove bind options from volumes #59


Annie to test.