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

- Annie Oelschlager 🪑
- Adam Vessey
- Brian Gregg
- Cary Gordon
- Jordan Dukart
- Kosh d'Entremont
- Stephen Szanati
- Seth Shaw 📝
- Yamil Suarez 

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

- https://github.com/Islandora/advanced_search/pull/90 Tests need fixing. Seth will comment.
- https://github.com/Islandora/islandora_ci/pull/27 Seth merged.
- https://github.com/Islandora-Devops/islandora-starter-site/pull/226 Annie merged.
- https://github.com/Islandora-Devops/islandora-starter-site/pull/220 Seth updated the branch. Annie will merge if tests pass.
- https://github.com/Islandora-Devops/islandora-starter-site/pull/222 Waiting for MIG & Joe on this one.
- Szanati asked about collections missing from OAI-PMH. This is either a Views filter issue OR an indexing issue. Seth suggested finding an item that *should* be there and then checking the `GetRecord` for the corresponding ID to see if it is in the index or directly check the MySQL database tables for the set membership.
- Szanati asked about Mirador's "add resource" button not working. Annie indicated it would be a CORS issue. Seth suggested turning it off with the theme hook. Theme might not support that, but it was suggested that CSS could turn it off.
- Annie is having trouble with mimetype reporting, specifically with jp2, which seems to be happening since upgrading to 6. Annie will message Slack about it.
- Annie mentioned someone on Slack asking about batch deleting orphan media. Seth commented he wasn't aware of anything ready-made, but that he has done this using `php:cli` on occassion: user the user account switching to get a user with admin rights, load the delete media and files action, load by properties with empty `field_media_of`, pass the media entities to the delete action's execute. **Back up your system first!**