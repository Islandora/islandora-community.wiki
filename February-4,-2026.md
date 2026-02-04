## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* 🪑  📝
* Annie
* Brian
* Cary
* Joe
* Seth

## Attendees
- Tommy Keswick
- Yamil Suarez 📝
- Brian Gregg
- Joe Corall 
- Annie Oelschlager
- Rosie Le Faive
- Cary Gordon 
- Seth Shaw 🪑
- Adam Vessey
- Josh d'Entremont
- Aubrey Shanahan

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
1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora/advanced_search/pull/86
lint codebase, add lint/test to CI, add some tests #86

We debated if we need to smoketest these, and we are going to merge as is.

-- https://github.com/Islandora/islandora_mirador/pull/61
Fix config form for Drupal 11, lint codebase, add lint/test to CI #61

We debated if we need to smoketest these, and we are going to merge as is.


--  https://github.com/Islandora/islandora_mirador/pull/61
Fix config form for Drupal 11, lint codebase, add lint/test to CI #61

We debated if we need to smoketest these, and we are going to merge as is.


-- https://github.com/Islandora/advanced_search/pull/85
Field translation in field Dropdown is overwrite by the PR https://github.com/Islandora/advanced_search/pull/78 #85

Joe reviwed it, and will eventually merge to take adavntage of the linting the CI will handle.

-- https://github.com/Islandora/documentation/pull/2391
Revise documentation for exposing admin UIs #2391

Needs review.


-- https://github.com/Islandora/Crayfish-Commons/pull/70
Bump phpunit/phpunit from 9.6.21 to 9.6.34 #70

We may be retiring this repo, and may not be worth it. We will not put on this update.


1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)

-- https://github.com/Islandora/advanced_search/issues/82
[FEATURE] Items Per Page is not translatable to ideographic characters in Arabic, Chinese, ... #82

Was closed.



2. Review of [mailing list](https://groups.google.com/g/islandora) 

Talked about the FITS related email. Please sign open letter.



3. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora-Devops/isle-site-template/pull/123
fix WSLv2 bash bugs and test WSLv2 in GitHub Actions #123

Needs windows reviewers.

-- https://github.com/Islandora-Devops/islandora-starter-site/pull/220
Add fields for issue and volume #220

There is a related Drupal PR to this PR:
https://www.drupal.org/project/rest_oai_pmh/issues/3565745
Add fields to MODS for volume and issue.

We need to have the correct data to test this, but it seems that you can do testing without one PR depending on the other.


-- https://github.com/Islandora-Devops/sandbox/pull/41
6 3 3 #41

Merged.

-- https://github.com/Islandora-Devops/isle-site-template/pull/124
Add make sequelace command #124

macOS only, Tommy K will review.


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/222
OAI-PMH: add node canonical URL to <dc:identifier> #222

We had planned to bring this up to the metadata meeting.
Metadata slack was pinged again, Seth will wait a bit then merge of no comments come up in Metadata Slack channel.


4. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)

-- https://github.com/Islandora-Devops/isle-buildkit/issues/539
Could we add more language packs to Hypercube and Mergepdf images
#539

This is being tested still.

-- https://github.com/Islandora-Devops/islandora_demo_objects/issues/14
"Talking Drupal" audio service file is corrupted. #14

Being closed since we think this was a macos codec issue.


5. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)

Nothing to review.

6. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)

Nothing to review.

7. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)

Nothing to review.

-=-=-

-- Annie asked doing an RDF mapping for a thumbnail. The question came from Rebel.
This DGI module could help...
http://github.com/discoverygarden/dgi_image_discovery

This may also help or point to a possible apporach...
https://www.drupal.org/project/base_field_override_ui

https://github.com/discoverygarden/dgi_standard_oai/blob/455c954078aba8e3fa6fbf7b2511df3643bc0a8c/src/Plugin/OaiMetadataMap/DgiStandard.php#L585-L599

-- We talked about a Slack comment from Jared W. about duplicate media entries
https://islandora.slack.com/archives/CM5PPAV28/p1770066290121119

