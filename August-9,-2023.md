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
* Rosie Le Faive (chair)
* Seth Shaw
* Joe Corall
* Josh d’Entremont
* Stephen Szanati
* Jordan Dukart
* Alexander O’Neill
* Annie Oelschlager
* Josh Badal
* Adam Vessey
* Yamil Suárez
* Rebecca Power (notes)

## Agenda

1. Changing "Member of" to "Part of": https://github.com/LEAF-VRE/islandora-UX-useathon/issues/15 
1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+)
1. [PR Roundup for Islandora Cookbook - Link sorted by recently updated](https://github.com/Islandora-Labs/Islandora-Cookbook/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes
### Changing "Member of" to "Part of"



* [https://github.com/LEAF-VRE/islandora-UX-useathon/issues/15](https://github.com/LEAF-VRE/islandora-UX-useathon/issues/15) 
* Discussion of the connotation of ‘member’ vs. ‘part’ (member can be associated with many things whereas ‘part’ implies making up a whole). Change would make sense for community understanding. 
* UX change vs. code change–UX change is manageable but there are some concerns.
* Rosie to comment concerns before proceeding. 


### Pull Requests



* [https://github.com/Islandora/islandora/pull/968](https://github.com/Islandora/islandora/pull/968)
    * [https://github.com/Islandora/islandora/blob/2.x/modules/islandora_core_feature/config/install/field.storage.media.field_media_audio_file.yml#L17](https://github.com/Islandora/islandora/blob/2.x/modules/islandora_core_feature/config/install/field.storage.media.field_media_audio_file.yml#L17)
    * [https://github.com/Islandora/islandora/blob/2.x/islandora.module#L186-L187](https://github.com/Islandora/islandora/blob/2.x/islandora.module#L186-L187)
    * Doing an audit to determine what settings are optional or not after testing.
    * Going to test to ensure that it won’t break or uninstall a site that uses the core features.
* [https://github.com/Islandora/islandora/pull/971](https://github.com/Islandora/islandora/pull/971)
    * Adam: this could break existing code. 
    * [https://github.com/discoverygarden/basic_ingest/blob/0e18623fb17b0acc87719b4eef48d6ebad195da9/basic_ingest.module#L55-L93](https://github.com/discoverygarden/basic_ingest/blob/0e18623fb17b0acc87719b4eef48d6ebad195da9/basic_ingest.module#L55-L93) 
    * Best solutions are to add a toggle or create a separate module. Need to explore options.
* [https://github.com/Islandora/islandora/pull/970](https://github.com/Islandora/islandora/pull/970)
* [https://github.com/Islandora/islandora/pull/969](https://github.com/Islandora/islandora/pull/969)
    * Alexander to test.
* [https://github.com/Islandora/islandora_mirador/pull/29](https://github.com/Islandora/islandora_mirador/pull/29)
    * Merged.
* [https://github.com/Islandora/controlled_access_terms/pull/89](https://github.com/Islandora/controlled_access_terms/pull/89)
* [https://github.com/Islandora/controlled_access_terms/pull/104](https://github.com/Islandora/controlled_access_terms/pull/104)
    * Alexander to test.
* [https://github.com/Islandora/controlled_access_terms/pull/102](https://github.com/Islandora/controlled_access_terms/pull/102)
* [https://github.com/Islandora/openseadragon/pull/51](https://github.com/Islandora/openseadragon/pull/51)
* [https://github.com/Islandora-Devops/islandora-starter-site/pull/108](https://github.com/Islandora-Devops/islandora-starter-site/pull/108)
    * Alexander to test.
* [https://github.com/Islandora-Devops/isle-dc/pull/349](https://github.com/Islandora-Devops/isle-dc/pull/349)
    * Waiting for Kyle to update.
* [https://github.com/Islandora-Devops/isle-site-template/pull/9](https://github.com/Islandora-Devops/isle-site-template/pull/9)
    * Rosie & Nigel working on.
* [https://github.com/Islandora-Devops/isle-buildkit/pull/284](https://github.com/Islandora-Devops/isle-buildkit/pull/284)
* 


### Issues



* [https://github.com/Islandora/controlled_access_terms/issues/103](https://github.com/Islandora/controlled_access_terms/issues/103)