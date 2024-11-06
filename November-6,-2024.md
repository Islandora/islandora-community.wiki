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
* PRs
  - [Add Drupal 11 support #61 for Advanced Search](https://github.com/Islandora/advanced_search/pull/61)
  - needs smoke testing
  - This module needs tests!

* PR Roundup for Islandora DevOps
  - [Set DRUSH_OPTIONS_URI in Drupal container #410](https://github.com/Islandora-Devops/isle-dc/pull/410) - merged by Alex
  - [Add dependencies to allow FITS to analyze JP2's #353](https://github.com/Islandora-Devops/isle-buildkit/pull/353) - related to supporting jp2 processing
  - [Update patch_views.sh #408](https://github.com/Islandora-Devops/isle-dc/pull/408) - waiting for Don's response

* Issue Roundup
  - [setup.sh failing on Ubuntu 24.04 #46](https://github.com/Islandora-Devops/isle-site-template/issues/46) - Some are using codeservers.  Need to update setup.sh script to handle various linux versions.  

* Other Matters
  - Reverse proxy issues
    - Putting ISLE containers behind reverse proxy is very difficult. Getting a lot of timeout of errors.  Can this be done?  Needs more documentation.  
    - With respect to Cantaloupe, need to set [some REQUEST headers](https://cantaloupe-project.github.io/manual/3.1/deployment.html).  
    - Additional discussions can be found here https://islandora.slack.com/archives/CM6F4C4VA/p1597952569003300

