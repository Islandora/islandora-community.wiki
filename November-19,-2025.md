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
- Annie Oelschlager 🪑
- Josh d'Entremont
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


-- https://github.com/Islandora/scyllaridae/pull/164
[minor] Add allowInsecureArgs to yaml spec #164


Will wait for Tommy to test.

-- https://github.com/Islandora/documentation/pull/2375
added recipe section and instructions for minting DOIs #2375

Yamil and Annie will look over

-- https://github.com/Islandora/mirador-integration-islandora/pull/1
Inject plugin info by default. #1

Waiting on a conflict resolution

-- https://github.com/Islandora/advanced_search/pull/73
Override global display mode settings for each Search Results Pager block #73

Annie still needs to review

1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)


Nothing to review.



1. Review of [mailing list](https://groups.google.com/g/islandora) 

Nothing to review.


1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/212
Changing Display Contexts to Block Visibility #212

No updates yet.

1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)

-- https://github.com/Islandora-Devops/isle-buildkit/issues/479
Docker tags missing from docker hub #479

We talked about usign Github free tier to store our images, since Github right now syas they won't delete your images. Though that could cahnge, and they could start charging. We will start pushing to Github as a back up.

We talked about not doing the pinning of dependicaes, but it might be best to continue that practice. Though it woudl take a lot of effort to recreate specif images by removing all of the pinned versions.

docker buildx imagetools inspect islandora/solr:3.5.5

One observation is that our community images show up as being created "55 years ago" locally, and wonder if this is causing some of our issues.

We may want to reach out to community when we have a set "fix" or workaround for folks.

-- https://github.com/Islandora-Devops/isle-buildkit/issues/403
Rate limites on Docker hub is causing the auto delete tags to fail #403

No one had comments on it. 


-- https://github.com/Islandora-Devops/isle-buildkit/issues/472
Get rid of overriding convention for environment variables. #472


-- https://github.com/Islandora-Devops/islandora_demo_objects/issues/14
"Talking Drupal" audio service file is corrupted. #14




1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)

-- https://github.com/Islandora-Labs/Islandora-Cookbook/pull/19
Will deal with it later through DIG/DC.

-- https://github.com/Islandora-Labs/rfds/pull/1
RFD-0000 - Enhanced Event Data for Derivative Microservices #1

We encouraged folks to chime in.


1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)

Nothing to review.

1. Additional topics


-- FYI: Harvard is retiring FITS, there will be an upcoming meeting to discuss the future.

Slack mention:
https://islandora.slack.com/archives/C022W0BAR0C/p1763492386242819

https://github.com/harvard-lts/fits/wiki/2025.12.11-FITS-Transition-Planning-Meeting


Hello FITS Community,
Over the years, many of you have helped make FITS a widely used and well-loved tool. Thank you.
Harvard’s capacity to maintain and update FITS has steadily decreased. In addition, our upcoming migration to a new digital preservation repository includes its own tools for technical metadata extraction. Taken together, Harvard will no longer be able to host and steward the FITS project.
We want to discuss the path forward with the community. Please join an open conversation on FITS Transition Planning:
Date/Time:
- Thursday, December 11, 2025, 11:00 a.m. Eastern
Details & agenda:
- https://github.com/harvard-lts/fits/wiki/2025.12.11-FITS-Transition-Planning-Meeting
All are welcome. We encourage practitioners, contributors, and organizations that rely on FITS to attend and share perspectives on options and needs.
Thank you for your continued support of the project.
Regards,
Andrew Woods
Manager of Library Software Engineering | Library Technology Services
Harvard University Information Technology