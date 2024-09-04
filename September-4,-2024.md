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

## Attendees* Yamil Suarez (Chair)
* Alexander O'Neill (Notetaker)
* Annie Oelschlager
* Josh Dentrement 
* Don Richards 
* Adam Vessey
* Jordan Dukart
* Stephen Szanati 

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

## Islandora PR Roundup


https://github.com/Islandora/openseadragon/pull/62

Don: Should there be an announcement when this is made? 



Tickets to merge:


https://github.com/Islandora/openseadragon/pull/62
https://github.com/Islandora/islandora_mirador/pull/50
https://github.com/Islandora/controlled_access_terms/pull/130
https://github.com/Islandora/jsonld/pull/79
https://github.com/Islandora/advanced_search/pull/55
https://github.com/Islandora/islandora/pull/1020




Annie to merge.



https://github.com/Islandora/islandora/pull/1053

Context condition for Node Has term

Tester needed.



https://github.com/Islandora/islandora/pull/904

Feedback was left last week, PR author yet to reply.


# Islandora Issue round-up

https://github.com/Islandora/islandora_mirador/issues/51

Forcing Mirador to use HTTPS

Conversation is active, no one in call has anything to add.

https://github.com/Islandora/Alpaca/issues/93

Reverse proxy with Alpaca

Discussion that Alpaca remains difficult to debug.

## Islandora Devops PR Roundup

https://github.com/Islandora-Devops/isle-site-template/pull/61

Documentation is aligning with the current state of the template which 

https://github.com/Islandora/documentation/pull/2312

Asked Josh to ping Joe Corall to test / review.



https://github.com/Islandora-Devops/isle-site-template/pull/59

Some volumes don't use bind mounts so they are printing warnings.



Tests seems to be failing on all PRs.



https://github.com/Islandora-Devops/isle-site-template/pull/60

Annie requested that outdated documentation remain elsewhere for reference if someone is still running it.

Josh made Draft PR for Customizations documentation. ]

Annie to review.


Disucssion of why and / or when tests started to fail.



Generate secrets script is printing an error, Don mentioned that may be causing the downstream errors.


Josh mentions that the devf provile has the passwords hard-coded.

Yamil suggests we create an issue to track the failing test.



The script is trying to ping the Drupal server but is getting 500 errors, so there may be something broken in the PHP code.