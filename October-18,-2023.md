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
* Seth Shaw 🪑
* Rosie Le Faive
* Adam Vessey
* Alexander O’Neill
* Annie Oelschlager
* Joe Corall
* Josh d’Entremont
* Rebel Cummings-Sauls
* Stephen Szanati
* Willow Gillingham
* Yamil Suárez
* Rebecca Power ✏️

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+)
1. [PR Roundup for Islandora Cookbook - Link sorted by recently updated](https://github.com/Islandora-Labs/Islandora-Cookbook/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes
### Discussion of Namespaces for our Product (Rosie)



* Having some issues with Starter Site where islandora_mirador requires islandora/islandora, however the starter site has been using drupal/islandora. Composer is loading this package twice, and islandora doesn’t know they are the same thing. Unsure if we make the change to just drupal/islandora how that will affect current sites that use islandora/islandora. 
* Adam: replace key in composer do have islandora/islandora be drupal/islandora so it will map them as essentially the same thing. [https://getcomposer.org/doc/04-schema.md#replace](https://getcomposer.org/doc/04-schema.md#replace) 


### Pull Requests



* [https://github.com/Islandora/documentation/pull/2268](https://github.com/Islandora/documentation/pull/2268)
    * Merged
* [https://github.com/Islandora/islandora/pull/984](https://github.com/Islandora/islandora/pull/984)
    * Merged
* [https://github.com/Islandora/openseadragon/pull/56](https://github.com/Islandora/openseadragon/pull/56)
    * Merged
* [https://github.com/Islandora/documentation/pull/2266](https://github.com/Islandora/documentation/pull/2266)
    * Merged
* [https://github.com/Islandora/documentation/pull/2264](https://github.com/Islandora/documentation/pull/2264)
    * Annie to test this week
* [https://github.com/Islandora-Devops/isle-dc/pull/363](https://github.com/Islandora-Devops/isle-dc/pull/363)
    * Before merge, create documentation on how to switch from local to Starter Site
* [https://github.com/Islandora-Devops/isle-dc/pull/359](https://github.com/Islandora-Devops/isle-dc/pull/359)
    * Merged
* [https://github.com/Islandora-Devops/isle-site-template/pull/23](https://github.com/Islandora-Devops/isle-site-template/pull/23)
    * Rosie to review
* [https://github.com/Islandora-Labs/views_nested_details/pull/5](https://github.com/Islandora-Labs/views_nested_details/pull/5)
    * Rosie to test if time allows


### Issues



* [https://github.com/Islandora/Crayfish/issues/173](https://github.com/Islandora/Crayfish/issues/173)
    * Waiting on PR
* [https://github.com/Islandora-Devops/isle-dc/issues/356](https://github.com/Islandora-Devops/isle-dc/issues/356)
* [https://github.com/Islandora-Devops/isle-site-template/issues/22](https://github.com/Islandora-Devops/isle-site-template/issues/22) 
* [https://github.com/Islandora-Devops/isle-dc/issues/364](https://github.com/Islandora-Devops/isle-dc/issues/364) 
* [https://github.com/Islandora-Labs/views_nested_details/issues/1](https://github.com/Islandora-Labs/views_nested_details/issues/1)