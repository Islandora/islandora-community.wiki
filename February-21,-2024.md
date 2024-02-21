## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* 

## Attendees
* Yamil Suarez :chair: 
* Seth Shaw :spiral_notepad: 
* Don Richards
* Josh d'Entremont
* Adam Vessey
* Annie Oelschlager
* Stephen Szanati
* Rosie Le Faive
* Alexander O'Neil
* Nat Kanthan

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

- https://github.com/Islandora/controlled_access_terms/pull/114 needs a tester
- https://github.com/Islandora/documentation/issues/2286 Josh asked if we should bake this into our Docker deployments or make the volume mountable so it can be more easily editable. Annie agreed. Adam asked if the list of User Agents could be configurable in environment variables. Additional discussion about how to more efficiently support this moving forward.
- Side discussion on helping reputable bots avoid crawler traps on pages using facets as part of collection browse. Some suggestions recommended using "no-follow" on links. One option is to exclude those pages in `robots.txt` and rely on site-maps instead for crawlers to use. See https://www.drupal.org/project/simple_sitemap and https://dev.acquia.com/tutorial/beginners-guide-installing-simple-xml-sitemap-module-drupal.
- https://github.com/Islandora/documentation/issues/2285 This is for older versions of Ubuntu. Rosie will look into updating the page with more context.
- https://github.com/Islandora/documentation/issues/2282
- https://github.com/Islandora/Crayfish/issues/181 Closed.
- https://github.com/Islandora-Devops/islandora-starter-site/pull/130 Alex will test.
- https://github.com/Islandora-Devops/isle-dc/pull/369 Yamil can't test right now, but in a few weeks.
- https://github.com/Islandora-Devops/isle-site-template/pull/32 & https://github.com/Islandora-Devops/isle-site-template/issues/31 Rosie will add testing instructions.
- https://github.com/Islandora-Labs/islandora_awesome/pull/70 Neither Don nor Seth noticed that islandora_awesome was for Islandora 7, not the current version. Rosie pointed this out and then suggested, perhaps the Cookbook (which is for the newest version of Islandora) should be brought into the Docs site so it has greater visibility before "archiving" it. Seth agreed with this idea. Don will close the existing PR.

