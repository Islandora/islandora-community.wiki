## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Annie 📝
* Brian
* Cary
* Joe 🪑
* Yamil
* Josh

## Attendees
* Tommy K.
* Brian G.
* Yamil S.
* Josh d.
* Aubrey S.
* Annie O.
* Stephen S.


## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+org%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+org%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)
1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+org%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3AIslandora-Labs+sort%3Aupdated-desc)


## Minutes

-- We talked abotu the Drupal core pupdates, that were just released at the meeting started

https://www.drupal.org/sa-core-2026-017
https://www.drupal.org/sa-core-2026-018


1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+org%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora/islandora_ci/pull/45
merged

-- https://github.com/Islandora/scyllaridae/pull/216
merged 

-- https://github.com/Islandora/documentation/pull/2431
merged

-- https://github.com/Islandora/documentation/pull/2436
merged

-- https://github.com/Islandora/scyllaridae/pull/215
merged

-- https://github.com/Islandora/mirador-integration-islandora/pull/46
merged

-- https://github.com/Islandora/scyllaridae/pull/217
we will wait for tests to pass, before we merge it becuase it is a jump in version.
Looks like 2 tests failed.

-- https://github.com/Islandora/islandora_ci/pull/47
merged

-- https://github.com/Islandora/Crayfish/pull/233
Did not merge becuase the tests related to security audits did not pass.

-- https://github.com/Islandora/Crayfish/pull/235
Not passing audit tests.


2. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)


-- https://github.com/Islandora/islandora/issues/1119
drupal/islandora (version 2.19.1) tied to drupal/flysystem: ^2.0@alpha - Updates require to support Flysystem 3.x for Drupal 11 upgrade
 #1119

 There is an issue with running Drupal 11 and Flysystem  < v3.
 There is a comment in the issue with a pacth to work aruond this issue.




3. Review of [mailing list](https://groups.google.com/g/islandora) 
4. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+org%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora-Devops/isle-buildkit/pull/629
Waiting on a release from them before we can merge.

-- https://github.com/Islandora-Devops/sandbox/pull/70
Update non-major dependencies.

-- https://github.com/Islandora-Devops/isle-buildkit/pull/607
upgrade FEdora import/export tools
Needs testing.
Not sure if this is being used, or if we should replace the ".tar" based workflows.

https://islandora.github.io/documentation/installation/docker/site-template/backup/#fedora 
This is the documentation for how to back up and restore

-- https://github.com/Islandora-Devops/isle-buildkit/pull/617
Build our own NGINX to not have to wait for OS package managers (aports).

We need to think on this some more.

-- https://github.com/Islandora-Devops/.github/pull/21
merged

-- https://github.com/Islandora-Labs/.github/pull/23
merged

5. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)



6. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+org%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)


7. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3AIslandora-Labs+sort%3Aupdated-desc)


-- Josh asked if folks had set up Slor for exact matches, but that are case insensitive.


Brian D. Gregg (Nov 18, 2026, 1:56 PM)
This might be a hint: https://drupal.stackexchange.com/questions/186678/how-can-i-make-my-solr-search-case-sensitive
