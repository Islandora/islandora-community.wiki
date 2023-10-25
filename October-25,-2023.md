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
* Rosie 🪑
* Willow

## Attendees
* Rosie Le Faive 🪑
* Josh d’Entremont
* Don Richards
* Seth Shaw
* Adam Vessey
* Annie Oelschlager
* Joe Corall
* Stephen Szanati
* Yamil Suárez
* Rebecca Power ✏️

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
### Pull Requests



* [https://github.com/Islandora/documentation/pull/2264](https://github.com/Islandora/documentation/pull/2264) 
    * [https://github.com/Islandora-Devops/isle-buildkit/pull/294](https://github.com/Islandora-Devops/isle-buildkit/pull/294)
        * Whoever merges to make buildkit tags
        * Josh to add info on how to test
        * Annie to test
* [https://github.com/Islandora/islandora/pull/987](https://github.com/Islandora/islandora/pull/987)
    * Dropping for now–will make new PR to fix issue
    * [https://github.com/Islandora/islandora/blob/2.x/src/Form/IslandoraSettingsForm.php#L221-L226](https://github.com/Islandora/islandora/blob/2.x/src/Form/IslandoraSettingsForm.php#L221-L226)
    * 
* [https://github.com/Islandora/islandora/issues/989](https://github.com/Islandora/islandora/issues/989) 
* [https://github.com/Islandora/jsonld/pull/75](https://github.com/Islandora/jsonld/pull/75)
    * [https://api.drupal.org/api/drupal/core!modules!node!src!Entity!NodeType.php/class/NodeType/8.2.x](https://api.drupal.org/api/drupal/core!modules!node!src!Entity!NodeType.php/class/NodeType/8.2.x)
* [https://github.com/Islandora/Crayfish/pull/179](https://github.com/Islandora/Crayfish/pull/179)
    * Merged
* [https://github.com/Islandora/controlled_access_terms/pull/108](https://github.com/Islandora/controlled_access_terms/pull/108)
    * Merged
* [https://github.com/Islandora/openseadragon/pull/58](https://github.com/Islandora/openseadragon/pull/58)
* [https://github.com/Islandora/advanced_search/pull/42](https://github.com/Islandora/advanced_search/pull/42)
    * Some themes don’t include ‘block’ class which has been interfering with advanced search
    * Rosie to test
    * [https://api.jquery.com/category/selectors/](https://api.jquery.com/category/selectors/)
* [https://github.com/Islandora/openseadragon/pull/57](https://github.com/Islandora/openseadragon/pull/57)
    * Do we want to apply this to every form element? Is it beneficial? Consensus: makes sense to add them where we have them. Also add module to composer suggests
    * Annie to test
* [https://github.com/Islandora/islandora/pull/986/files](https://github.com/Islandora/islandora/pull/986/files)
* [https://github.com/Islandora/islandora/pull/985](https://github.com/Islandora/islandora/pull/985)
    * [https://github.com/Islandora/islandora/blob/572ffcf2e1c823a769173088af8f83773a4615c4/islandora.tokens.inc#L145-L191](https://github.com/Islandora/islandora/blob/572ffcf2e1c823a769173088af8f83773a4615c4/islandora.tokens.inc#L145-L191)
* [https://github.com/Islandora/Crayfish/pull/178](https://github.com/Islandora/Crayfish/pull/178)
    * Rosie to update Crayfish readme
* [https://github.com/Islandora/islandora_mirador/pull/37](https://github.com/Islandora/islandora_mirador/pull/37)
    * Merged
* [https://github.com/Islandora/islandora_mirador/pull/34](https://github.com/Islandora/islandora_mirador/pull/34)
    * Rather than doing it this one (one step at a time), have one big suite of PRs that do everything at once. Minimize issues. Rosie to work on
* [https://github.com/Islandora/openseadragon/pull/55](https://github.com/Islandora/openseadragon/pull/55)


### Issues



* [https://github.com/Islandora/islandora/issues/988](https://github.com/Islandora/islandora/issues/988)
    * As soon as PR is merged we’re good to go
* [https://github.com/Islandora/islandora_mirador/issues/35](https://github.com/Islandora/islandora_mirador/issues/35)
* [https://github.com/Islandora/Crayfish/issues/176](https://github.com/Islandora/Crayfish/issues/176)
    * ISLE Build kit merge from last week should have fixed this
    * Rosie to advise testing on 2.0.4
* [https://github.com/Islandora/documentation/issues/2262](https://github.com/Islandora/documentation/issues/2262)
    * Parent ticket for PHP 8.2 stuff