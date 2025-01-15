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
* Annie

## Attendees
- Annie Oelschlager 🪑
- Seth Shaw 🗒️
- Adam Vessey
- Brian Gregg
- Joe Corall
- Jordan Dukart
- Josh d'Entremont
- Laurin Penland
- Stephen Szanati
- Rosie Le Faive
- Alexander O'Neill

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [@adam-vessey](https://github.com/adam-vessey): To discuss: Islandora's drupal.org presence: issue queue, workflows? Being able to credit contributions on d.o?
1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+)
1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes

- Drupal.org presense
  - Seth agreed that we should try to embrace more of the Drupal.org workflows; however, we should probably wait until the new community manager is on board. No one voiced objections to this.
- https://github.com/Islandora/Crayfish/issues/183 : they will generally report "I'm here" but not that they are setup to work correctly. E.g. Houdini having imagemagick with JP2 support.
  - Those types of checks can be hard to write. One could hook into testing framework.
  - Rosie mentioned we could do better in documenting how/where to check logs for diagnosing issues.
  - With ISLE most stuff is going to the docker logs, but CrayFits ([for example](https://github.com/roblib/CrayFits/blob/2a14ebfb1e64789d7c16c01ef7492b5e7aecb077/src/Controller/FitsController.php#L36)) has logging hard-coded elsewhere.
  - "I'm here" is sensible for a health check, but "does it work" is more appropriate as a one-time in the image build/install process.
- https://github.com/Islandora-Devops/isle-buildkit/pull/370
  - Adds health-checking. Looks really helpful.
  - Question of doing this with Alpaca since when it isn't working it doesn't usually *die*. (This is usually because Alpaca gets logjammed instead of outright failing.)
  - Seth asked for testing instructions.
- Annie asked about creating a release of [`advanced_search`](https://www.drupal.org/project/advanced_search), which we tabled until the end of the meeting.
- Rosie mentioned [Drupal CMS](https://www.drupal.org/project/cms). Is anyone interested in checking it out? Recipe-based.
  - Seth's concern is microservices working with it.
  - Rosie asked about Crayfish as a Service that we could call. Joe responded that it could be done, we just need to get Alpaca into ddev. Adam mentioned some services do require the service to have web-access to the file, which obviously doesn't work on a local install the external service can't resolve.
  - Annie points out that, even if we could get the microservices working, ddev support is essentially yet another isle-dc or isle-site-template.