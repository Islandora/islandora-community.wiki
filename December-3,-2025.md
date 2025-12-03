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
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)
1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes
### PR Round up Islandora Org.
* https://github.com/Islandora/advanced_search/pull/78 - Leave alone for now.
* https://github.com/Islandora/Alpaca/pull/94 - Table until we come back to this in a little bit.
* https://github.com/Islandora/documentation/pull/2380 - Document PR - waiting for approval.
* https://github.com/Islandora/controlled_access_terms/pull/150 - Task: Needing to be updated.

### Issue Round up Islandora Org.
* Nothing new to address.

### Mailing list.
* Nothing new to address.

### PR Round up Dev Ops 
* https://github.com/Islandora-Devops/sandbox/pull/39 - Left a comment on the PR.
* https://github.com/Islandora-Devops/isle-buildkit/pull/501 - Having issues with getting ISLE DC or site template to work.  Will try again with Dev instance (Seth).  Annie working on cantaloupe working.
* https://github.com/Islandora-Devops/islandora-starter-site/pull/221 - Ok with merging (Annie)
* https://github.com/Islandora-Devops/islandora-starter-site/pull/212 - Requested some fixes.  Waiting on those.

### Issues for Dev Ops
* Nothing new to address.

### PR Round up Islandora Labs.
* Nothing new to address.

### Issues Round up Islandora Labs.
* Nothing new to address.

### General discussion.
Welcome to Debbie Cornell from William & Mary.
Debbie: Q: Can we replicate main search box on sub pages?  A: Yes should be able to be done.  Patrons are not happy with the smaller search bar on sub pages. If it is a block, go into the block configuration and set it to show up on what types of pages.  If it is not a block, it is possible that looking into the backend is needed.  Number of ways to do this.

Adam Vessey:
Media issue with trying to save a file on disk.  Would it break anything with using a zero byte file so that it has something to hash?  See: https://github.com/Islandora/islandora/blob/39def58b69b6c9d5b942eb0ff1e76128e78f2cce/src/MediaSource/MediaSourceService.php#L285-L291 
Tommy: Using file hash and file filled path and sees errors/warning in the log. Will look into his stuff as well to see if it is related.
Consider a toggle - do a POC then decide if we want to toggle it.

Yamil: 
Who is already running tag 6.0? Annie is already running it.  Mitch MacKenzie: We are moving to 5 in January, and then to 6 in February.

_Notes taken by Brian Gregg._








