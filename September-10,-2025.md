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
* 

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)
1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes
PR Round up Islandora Org
Nothing to address.

Issue Roundup Islandora Org - 
Issue: (https://github.com/Islandora/Crayfish/issues/190) - Overwriting a particularly large file can run out of time and leave it hanging in the temp folder.  Add a change to starter site config template instead of code update for crayfish.  Comments to be added to the issue.  There might be a more simple solution to implement.  Suggestion to check for file name collisions in the temp directory when creating temp files.  Questions about scope of the problem and extent of the problem.  Suggested to obtain client requirements and environment for more context.  Discussion about does this happen for other derivative file creation.  Mention of Joe's scyleride(?) ffmpeg used instead of Homarus may be an alternative.  Suggestion to use random file names for temp file creation.  May need to review other services to check on each one.  Incoming reply from the initial reporter agrees with Adam's suggestion.  Providing information in the Issue on how to adjust this currently with a suggestion on how to handle this in general. 

Mailing List-
Date change for Sept. open meeting.
Announcement of Discovery Garden and Born Digital merge. - Brief discussion about the merge - members are looking forward to the out come of the merge.

PR Roundup for Islandora DevOps - 
Nothing to Address

Issue Roundup Islandora DevOps - 
Nothing to Address

PR Roundup for Islandora Labs - 
Nothing to Address

Issue Roundup Islandora Labs - 
Nothing to Address

Other Topics - 
Report from Laurin: She's having problems with Docker volumes on her new local Apple computer.  System reports that it can't find the volumes or responds with Permission Denied. If you comment out the volumes, the images come up.  When using 'Make fetch stage' all volumes fail including Drupal. Cary mentioned that Apple has controls that may not allow you do things as expected, and may need to change Apple settings to get around these restrictions.  Yamil mentioned that Laurin may need to customize some of the "Make targets" in the Makefile.  Yamil offered to have a one-on-one with Laurin or via Slack.  Suggestion to look at Docker Compose volume definitions to make sure they are OK (match ISLE-DC).  May be related to "old" volumes.  Laurin confirmed removing all volumes before starting again.  Volume creation seems to be issue here.  Suggestion to use docker compose file from old laptop and re-use. Laurin confirmed that this was the case.

Quick Discussion on Video/Audio files in Islandora.  Mentioned usage of Kaltura or PeerTube or increasing variables to handle longer processing and/or cache warming of video/audio content.















