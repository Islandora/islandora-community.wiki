## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don
* Seth 🪑
* Rosie
* Willow

## Attendees
* Rosie Le Faive (notes)
* Seth Shaw
* Yamil Suarez (chair)
* Alexander O'Neill
* Adam Vessey
* Annie Oelschlager
* Jordan Dukart
* Jessica Colati
* Joe Corall
* Stephen Szanati
* Willow Gillingham

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. https://github.com/Islandora-Devops/isle-dc/pull/347/files
1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+)
1. [PR Roundup for Islandora Cookbook - Link sorted by recently updated](https://github.com/Islandora-Labs/Islandora-Cookbook/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes

### Pulls

* https://github.com/Islandora/islandora/pull/980 - needs to remove file. 
* https://github.com/Islandora/openseadragon/pull/55 - needs caching things, which are less scary than they sound. But there are currently two PRs (also #51). Needs a max age to be set. There was some discussion of whether anonymous gets tokens (Adam believes they do).  There is another PR (#40) by Danny that does the same thing. Alexander to ping the PR authors and lead us to a unified solution.
* https://github.com/Islandora/advanced_search/pull/36 - Willow will test this week or next.

### Issues

* https://github.com/Islandora/documentation/issues/2262 - just a documentation that 8.2 needs to be accommodated.
* https://github.com/Islandora/islandora/issues/978 - tension between auto-filling (static) vs dynamic (i.e. would change when the description on the parent changes). Could we use tokens? Another piece missing is that alt-text only gets populated when added during the UI. Anything else (Workbench, putToNode(), Migrate) and alt text might not populate. Another accessibility issue (from Wave) - is that if you have the text describing the content on the page, you don't have anything to add, so it's annoying to have it twice. A drupal.org issue was brought up: https://www.drupal.org/project/drupal/issues/1291262 
* https://github.com/Islandora/islandora/issues/975 - already discussed in PR islandora#980

### Mailing List

* https://groups.google.com/g/islandora/c/2Mb4MssLdeM - Open Meeting Reminder

### PR (devops)

* https://github.com/Islandora-Devops/isle-buildkit/pull/289 - needs reviewer - 
* https://github.com/Islandora-Devops/isle-dc/pull/347 - was able to get PHP 8.1 site up (as long as it has the previous PR in too).
* https://github.com/Islandora-Devops/isle-site-template/pull/18 - couldn't get site template working because of homebrew java. once using the openjdk installer, this works. Merged live.
* https://github.com/Islandora-Devops/isle-buildkit/pull/284 - a month ago.

### Issues (devops)

* https://github.com/Islandora-Devops/isle-dc/issues/357 - 2 weeks old, skipped.

### Cookbook

* nothing to report.

### Other

* Last week we discussed cantaloupe's delegates.rb file. If we want people to be able to test something that takes a lot of config, how to best "push the image" that could be used by others for testing? (not concluded)

* [Utility scripts](https://github.com/Islandora-Devops/isle-buildkit/blob/main/drupal/rootfs/etc/islandora/utilities.sh#L542) in Isle-Buildkit specify solr version 7.1. What needs to be done to get the configs set in a less hard-coded way?