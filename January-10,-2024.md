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

### Pull requests - Islandora
* https://github.com/Islandora/documentation/pull/2278 -- we trust dependabot; merged.

### Issues - Islandora
* https://github.com/Islandora/documentation/issues/2277 -- issue is with Drush with drupal 10 on the playbook - we'll wait till the author replies.
* Seth and Adam have been looking at IIIF working with authenticated users. Not finished yet but in progress.

### Google Group
* Matomo - Seth has been replying; they've mostly figured it out. Seems to boil down to Drush-on-Drupal-10-on-the-playbook issue 

### Pull requests - Islandora Devops
* https://github.com/Islandora-Devops/sandbox/pull/10 -- Sandbox is currently running off the sandbox tag, which is very old, tried to update to 2.11(?) but there were some issues with books; Islandora (module) has some commits that are not in a release. Issues with using JP2s; cantaloupe properties need to be set to manual selection mode (should be fixed by now) - just need to pull in a more recent tag to get the recent fixes. Alexander mentioned we should be pulling from Drupal.org instead of from Packagist under the Islandora namespace.  Alan will update the sandbox as soon as he can get a locally working copy. Docs on the whole buildkit stack and how they're built, deployed, etc would be useful. Todo: create a release of islandora and put it on d.o.
* Features - Rosie will write a notice to the mailing list about removing features.
* https://github.com/Islandora-Devops/islandora-playbook/pull/271 - needs a tester who can run ansible.

### Issues - islandora Devops
* https://github.com/Islandora-Devops/islandora-playbook/issues/269 - discussed in playbook/271 above.
* https://github.com/Islandora-Devops/isle-dc/issues/371 - Yamil left a comment but the author hasn't responded. The traefik cert seems to be back in working order. 

### Labs - nothing changed.

### Discussions - nothing changed.