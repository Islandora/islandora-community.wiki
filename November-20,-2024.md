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
* Seth Shaw (Chair)
* Alexander O'Neill (Notetaker)
* Adam Vessey
* Annie Oelschlager
* Brian Gregg
* Don Richards
* Joe Corall
* Josh D'Entremont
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

### Islandora Issue Roundup

https://github.com/Islandora/islandora/issues/1064

Joe: Ticket updated with reference to older ticket.

Adam raised issue of if different stemming options might be needed if you are indexing multilingual content.
https://github.com/Islandora/documentation/issues/2353

Drupal 11 and the Context module #2353

Ticket to hold discussion of successor to Context module in Islandora.

Seth: we built a lot of things around Context to make it work with Islandora.

ECA is intended to be more abstract and capable. This makes it inherently more complicated.

Brian: 
2:13 PM, Brian Gregg to Everyone, There is a good learning curve to ECA.

### Islandora-Devops PRs

https://github.com/Islandora-Devops/isle-dc/pull/408

Update patch_views.sh #408

Still getting syntax error. Passing back to Don

https://github.com/Islandora-Devops/isle-dc/pull/411

Fix nightly tests #411

Seth merged.

https://github.com/Islandora-Devops/islandora-starter-site/pull/172

Have dependabot run composer update for us #172

Joe: This might be helpful to keep things updated.

Seth merged.

https://github.com/Islandora-Devops/isle-site-template/pull/77

Enhancements to locally running CI tests #77

Joe: added support for Mac, testing starter site PRs by specifying the branch.

Set merged

Adam raised concern that the final test might not show a successfully installed Drupal and we should check for a string on the page. Deferred to future improvement.

https://github.com/Islandora-Devops/islandora-starter-site/pull/173

composer update(deps): bump drush/drush from 13.3.2 to 13.3.3 #173

Minor updates to some dependencies like Drush

Seth merged.

### Islandora-Devops Issues

No new issues.

### General Discussion

Josh: EZ ID says they no longer support generating ARKs. 

Seth: wrote the EZ ID  Dont' know if anyone else is using it.

Josh: It's part of DGI actions as well

Seth: EZ Id was originally part of a Univeristy of California project, so it may not be available outside of that.

Josh: Don MOses mentioned looking at what UTSc ahs built. Needs to be Dockerized. Will try to get that working and report back.

--

Brian: How do you test your changes?

Seth: There was talk of a 'how to test PRs' document being made, unsure where it might be or the state of it.

Josh: https://islandora.github.io/documentation/contributing/testing-a-pull-request/

Seth prefers to test using DDev because of easier debugging.

If it's purely config he also uses the Sandbox for testing.

Users shared experiences with ISLE-DC, site tempalte, VMs, etc.

Seth has a harder time because on Windows the WSL makes it more difficult to use the stacks out of the box.

--

Seth: How many people will be here next week?

There might be a couple so not officially cancelling next week's tech call.