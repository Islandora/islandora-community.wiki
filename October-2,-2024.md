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
* Seth Shaw (chair)
* Alexander O'Neill (Note taker)
* Josh d'Entremont
* Adam Vessey
* Annie Oelschlager
* Brian Gregg
* Don Richards
* Stephen Szanati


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

### Islandora PRs
https://github.com/Islandora/islandora/pull/1058heading level 1 2 items Add Context Conditions for term_is_published and media_is_published. #1058
Add Context Conditions for term_is_published and media_is_published. #105 
Alexander to review\



https://github.com/Islandora/islandora/pull/1038

Header Link Settings

Adam suggests there should be an update hook to add the settings.

https://github.com/Islandora/islandora/issues/1056

Add support for Croissant #1056

No discussion


https://github.com/Islandora/controlled_access_terms/issues/135

Push to drupal.org not working #135

Annie said Joe fixed it for other accounts using a person access token.

Annie suggests the tokens should be on the project bot account, Seth agrees but working is better than not and is not having luck getting it to work .

Seth added other committers who were not listed on the project.

https://github.com/Islandora/islandora/issues/1055


[BUG] IslandoraUtils.php#getReferencingMedia very slow in certain circumstances #1055

Adam notes that there are known issues with Groups when dealing with large numbers of nodes.



Seth notes that very authorization module makes very large SQL queries.



Adam suggests that the latest version of groups is more efficient, DGI has a current site that has millions of nodes with groups and it works for them.



### DevOps PR Roundup

https://github.com/Islandora-Devops/isle-site-template/pull/68

Add traefik readTimeout #68

Seth to re-run tests.




https://github.com/Islandora-Devops/islandora-starter-site/pull/163

Solr hOCR search #163

Annie to test.


  
### Discussion of Syndication with sttructed data
  
Seth mentions that the RDF syndication does not support a data hierarchy within a JSON-LD object.

### Alexander question about views and relationship filters

Can you do the equivalent of the 'node has ancestor' context condition in views?

Seth says this is quite difficult because of the nature of how Views is a query builder.

He suggested one way that he's solved this in the past was to make a Solr-based view and added the ancestor field relationship as a Solr field. 
 