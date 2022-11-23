## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don 
* Seth 
* Rosie
* Willow 🪑 (for last time)

## Attendees


## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+sort%3Aupdated-desc) * **note: we didn't get to any Issues last week, so please go back 14 days.**
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes

### Issues

* https://github.com/Islandora-Devops/isle-dc/issues/313 - seems to be fixed, though library stuff breaking is weird/bad.
* https://github.com/Islandora-Devops/isle-buildkit/issues/248 - Might be contexts, causing the infinite loop (action A triggers Action B triggers Action A?) - try disabling all contexts. If we still get duplicates when triggering manually, then we can isolate the problem to the Alpaca etc part of the stack.
* https://github.com/Islandora/islandora_mirador/issues/4 - discussing in PRs
* https://github.com/Islandora-Devops/islandora-playbook/issues/225 - ignoring
* https://github.com/Islandora/islandora_mirador/issues/13 - assigned to rosie.
* https://github.com/Islandora-Devops/isle-dc/issues/306 - will be addressed in PRs
* https://github.com/Islandora-Devops/isle-dc/issues/311 - alxp having code server errors in isle. Nigel's advice didn't help. Maybe ask Noah? Or try installing xdebug manually (Jared). 
* https://github.com/Islandora/documentation/issues/2189 - wrong repo?
* https://github.com/Islandora/islandora-starter-site/issues/21 - waiting on Nigel to see if there's still an issue
* https://github.com/Islandora/islandora_mirador/issues/11 - testing if this is still a problem
* https://github.com/Islandora-Devops/isle-buildkit/issues/261 - staying in the issue queue.

### Pull Requests
* https://github.com/Islandora/jsonld/pull/68 - Seth and Jared workign on it. 
* https://github.com/Islandora/Crayfish/pull/170 - Seth to look at.
* https://github.com/Islandora-Devops/islandora_install_profile_demo/pull/30/files - can merge?
* https://github.com/Islandora/islandora/pull/911/files - Can be merged
* https://github.com/Islandora/islandora/pull/907 - waiting on Adam/review. Mostly housekeeping.
