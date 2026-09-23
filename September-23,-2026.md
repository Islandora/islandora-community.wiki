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
* Yamil
* Josh

## Attendees
* 

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

### Controlled Access Terms/OAI-PMH at Univ. of Pittsburgh - Challenges we're running into. (Clinton Graham)
> Pitch: Want to target a particular relator in the token lookup.
> 	Clinton to create PRs for review.

> Scope: How large - Just the controlled access terms - One change to the hook and new config form. PR's most likely to various components.

> OAI-PMH Sets: Member view based. Controlled by contextual filter. Josh - Collection Sets. Member of as a contextual filter. Suggestion to add a field to indicate if is a set? (True/False). Adding a field is how it's been done in the past and is simple to do.

> Strategic Perspectve: Best way to communicate with the community? Slack/PRs. 
> Todo:
>    Josh - Provide screenshots
>    Clinton - Testing results posted to Slack.

> Annie noted the Request for Discussion form for larger requests: https://github.com/Islandora-Labs/rfds 

> Suggested to touch base with Joe Corral regarding the OAI-PMH module.

### Normal agenda:
1. [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
* https://github.com/Islandora/scyllaridae/pull/208 - Ignored for now.
* https://github.com/Islandora/documentation/pull/2414 - Ignored for now.
* https://github.com/Islandora/openseadragon/pull/83 - Merged
* https://github.com/Islandora/scyllaridae/pull/207 - Merged
* https://github.com/Islandora/Crayfish/pull/229 - Merged
* https://github.com/Islandora/openseadragon/pull/77 - waiting for a response.
* https://github.com/Islandora/Crayfish/pull/228 - Merged
* https://github.com/Islandora/Crayfish/pull/227 - Merged

2. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)
* https://github.com/Islandora/islandora/issues/1105 - Made it unfail for now.


3. Review of [mailing list](https://groups.google.com/g/islandora) 
* Announcements for various components/camp/showcase meetings and events.
* Aubrey noted looking at how to get the content from the camp out to others (recordings).

4. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)
* https://github.com/Islandora-Devops/.github/pull/18 - Merged
* https://github.com/Islandora-Devops/isle-buildkit/pull/602 - Merged 

5. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)
* https://github.com/Islandora-Devops/isle-site-template/issues/169 - if .env is provided to a clean build then it does not generate secrets or certificates - noted that this needs fixed.

6. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
* N/A

7. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)
* N/A

## Minutes
Questions from Slack:
1. Has anyone developed wildcard search support for Mirador? Solr searches with wildcards show results for paged content, but Mirador itself can’t process those searches natively.
  A: This is an outstanding issue due to Solr mode search descrepencies. Not sure where the issue stems from - related to not using the same solr search operator(s) in different views.

2. Some weird behaviour with Advanced Search: if “Search All Fields” is turned on, we’re finding that items without the keywords anywhere in their metadata are showing up in the results.
For example, the search term “peach” - in a standards search, returns over 29,000 results: https://bcrdh.ca/solr-search/content/grid?search_api_fulltext=peach&not_type=&is_type=&member_of_op=%3D&member_of%5Bvalue%5D=&search_api_fulltext_1=&field_ancestors=&sort_by=title&sort_order=ASC&display=grid&items_per_page=30
But in the advanced search, the same keyword in “all fields” returns over 143,000 results: https://bcrdh.ca/solr-search/content/grid?a%5B0%5D%5Bf%5D=all&a%5B0%5D%5Bv%5D=peach
  A: Solr Configuration Issue is suggested.

3. Cary notes that there are 16 security notices released today - Drupal web form is included. (https://www.drupal.org/sa-contrib-2026-175)

_Submitted by: Brian Gregg 9/23/2026_