## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Annie
* Brian
* Cary
* Joe
* Seth

## Attendees
- Joe Corall 
- Yamil Suarez 📝
- Jordan Dukart
- Tommy Keswick
- Annie Oelschlager
- Kyle Huynh
- Cary Gordon 🪑
- Seth Shaw
- Josh d'Entremont
- Rosie Le Faive
- Brian Gregg
- Nat
- Stephen Szanati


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

-- https://github.com/Islandora/scyllaridae/pull/162
Joe will look into this.

-- https://github.com/Islandora/documentation/pull/2375
added recipe section and instructions for minting DOIs #2375

Josh will tweak thsi and then we will merge it

-- https://github.com/Islandora/mirador-integration-islandora/pull/15
Update bump-dependencies #15

This PR is about an month old, not a pressing security issue. Though it needs more research.

-- https://github.com/Islandora/controlled_access_terms/pull/150
Validate date intervals - start date must be before end date #150

still waiting on submitter to update their tests, if not the PR will go "stale."

-- https://github.com/Islandora/advanced_search/pull/73
Override global display mode settings for each Search Results Pager block #73


-- https://github.com/Islandora/mirador-integration-islandora/pull/1
Inject plugin info by default. #1

It is an older PR, but if Adam fixs the conflict, Seth will test it.



1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)

-- https://github.com/Islandora/controlled_access_terms/issues/147
[USE CASE] Set default Relationship Type (only) for field #147

Last week we talked about it. It was suggested to cahnge the order of the fields.

This use case will be closed, and we will create some documentation update to suggest a workaround to get this to work they way Tommy wanted.


-- https://github.com/Islandora/documentation/issues/647
Meta Issue: RDFUX  #647

Needs someone to submit a PR, or it will be close automatically.



1. Review of [mailing list](https://groups.google.com/g/islandora) 

Nothing to review.



1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora-Devops/isle-buildkit/pull/489
Update all non-major dependencies #489


Waiting on OCR highlight plugin update, then this will be addressed.


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/212
Changing Display Contexts to Block Visibility #212

Rosie thinks this still needs some tweaks and then it can be tested, then merged.



1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)

-- https://github.com/Islandora-Devops/isle-buildkit/issues/479
Docker tags missing from docker hub #479

We spoke about it in recent weeks.
We don't have solution, since Dockerhub remove images that are older than 6 months.
An incomplete workaround is to skip verion 4 and got o version 5.x, since images are deleted by Dockerhub after about 6 months.

Annie and Yamil will think if were to add this warning in the docs or Isle README.md

-- https://github.com/Islandora-Devops/isle-buildkit/issues/403
Rate limites on Docker hub is causing the auto delete tags to fail #403

We think this may not eb an issue if Dockerhub is autoamtically deleteing older images.

-- https://github.com/Islandora-Devops/isle-buildkit/issues/472
Get rid of overriding convention for environment variables. #472

Joe has been tripped up by this behavior too.
Example: DBuser in base versus MariaDBUser in maraidb image.
He will add some exmaples. 

-- https://github.com/Islandora-Devops/islandora_demo_objects/issues/14

Folks will check locally for a working copy of audio file.

-- https://github.com/Islandora-Devops/isle-buildkit/issues/260
Deprecate Drupal utility scripts #260

Should we start by doing an audit?
Joe does not think this is a high priority.
Need to review to see what could be cleaned up.


-- https://github.com/Islandora-Devops/isle-buildkit/issues/374
update Cantaloupe JDK to 22 #374

We have uprgaded to a more recent version of the JDK, but we will not do more changes. What was done, the upgrade, may be enough.



1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)


-- https://github.com/Islandora-Labs/Islandora-Cookbook/pull/19
Create remote-media.md #19

Annie needs to reply to him to tell them the new approach.


-- https://github.com/Islandora-Labs/rfds/pull/1
RFD-0000 - Enhanced Event Data for Derivative Microservices #1

It will be reivisited at TAG meetign today.
Still open to feedback.





1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)



-- https://github.com/Islandora-Labs/.github/issues/1

Nothing to do for this.


1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)



1. Slack open discussions

https://islandora.slack.com/archives/CM6F4C4VA/p1761888622600369


https://islandora.slack.com/archives/C019U12D44Q/p1762272887083449

