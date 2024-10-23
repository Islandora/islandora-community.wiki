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


* Annie Oelschlager (Chair)
* Alexander O'Neill (Notetaker)
* Jordan Dukart
* Adam Vessey
* Seth Shaw
* Joe Corall
* Josh d'Entremont
* Stephen Szanati
* Don Richards
 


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


https://github.com/Islandora/islandora/pull/1060

Draft: islandora#1059: Prevent error when Media lacks a File #1060
Seth enabled tests, unsure if this is ready for review or not.

Open question: Do we want to add logging for this?

Jordan mentioned this Drupal.org issue: https://www.drupal.org/node/2934989

https://github.com/Islandora/Crayfish/issues/182

[BUG] weird SSL issue with Houdini #182

Seth: it looks like their Fedora is behind HTTPS. This likely means they aren't using ISLE since that would already be set up.

Seth replying to ask for more info.

https://github.com/Islandora/islandora/issues/1061

[BUG] Initial attempt to write to file may fail if directory does not exist #1061

https://github.com/Islandora-Devops/isle-dc/pull/320

Add set-codebase-owner function #320

This does not seem to be a full fix.

WSL 2 is the reason this PR is resurrected.

We were hoping this PR would fix that issue but it didn't.

The difference with why it doesn't 

https://github.com/Islandora-Devops/isle-dc/issues/409

## General discussion

Don asked if there was documentation realted to how to pull the latest tag in ISLE.

Josh found this in response: https://islandora.github.io/documentation/installation/docker/site-template/updating/