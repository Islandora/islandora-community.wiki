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
* Joe 🪑
* Seth

## Attendees
* Joe Corall
* Jordan Dukart
* Adam Vessey
* Annie Oelschlager
* Aubrey Shanahan
* Josh d'Entremont
* Rosie Le Faive
* Seth Shaw
* Stephen Szanati
* Yamil Suárez
* Nat Ledchumykanthan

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
### PR Roundup
* https://github.com/Islandora/scyllaridae/pull/176, docs PR that was merged.
* https://github.com/Islandora/islandora_mirador/pull/63, in-flight PR that has a review present.
* https://github.com/Islandora/documentation/pull/2394, [kylehuynh205](https://github.com/kylehuynh205) as a committer 🎉 .
* https://github.com/Islandora/advanced_search/pull/90, Joe to look at the associated tests.

### Issues
No new Github issues.

* Security issue that was reported via Drupal.org discussed; fairly mitigated, associated PR https://github.com/Islandora/islandora/pull/1097.
* Discussion of the process, kudos to Joe and Rosie for taking point.
* Another further PR to come from Rosie.
* Discussion from Joe with respect to having a hardening best practise.
* Annie asks for clarity around reproducible steps.
* Rosie highlights the mutable of existing files by replacing the content and suggests whether that needs to be re-thought within the context of how Islandora handles files and revisions.
* Discussion follows around approaches to how to handle revisions:
  - Create revisions and have a "lifecycle" that dictates when they are cleaned up.
  - Annie raises the need to engage the broader community for input before changing defaults.
  - Seth highlights that the original logic is likely within the Islandora documentation issue queue.


### Mailing List
* Reminder that periodically the tech call will be at a different time to support contributors in different timezones beginning in March.

### DevOps PRs
* https://github.com/Islandora-Devops/islandora-starter-site/pull/229, Joe to review.
* https://github.com/Islandora-Devops/islandora-starter-site/pull/228, bumping of minor module versions including `rest_oai_pmh`.

### DevOps Issues
No new Github issues.

### Islandora Labs
No new Github issues or discussions.

### Islandora Slack Support
* Discussion of https://islandora.slack.com/archives/C019U12D44Q/p1762355247059469?thread_ts=1762169987.988339&cid=C019U12D44Q around a `flysystem` patch not being able to be applied.
* https://islandora.slack.com/archives/C019U12D44Q/p1771613786700249, Mirador highlighting question.

