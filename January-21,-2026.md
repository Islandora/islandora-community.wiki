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
* Seth

## Attendees
- Annie Oelschlager
- Yamil Suarez 📝
- Joe Corall 
- Cary Gordon 🪑 
- Josh d'Entremont
- Mitch MacKenzie
- Stephen Szanati
- Seth Shaw
- Tommy Keswick
- Adam Vessey
- Jordan Dukart
- Brian Gregg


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


-- https://github.com/Islandora/islandora_ci/pull/19
Pass -W flag when requiring core-dev #19

Needs more testing

-- https://github.com/Islandora/islandora/pull/1094
Fix IIIF config form for Drupal 11 #1094

Need to wait for pull 19 above sicne in needs CI to work


-- https://github.com/Islandora/islandora_mirador/pull/61/files
Fix config form for Drupal 11 #61

Just needs review, amd does not rely on the CI pull 19
Annie will review


-- https://github.com/Islandora/islandora_mirador/pull/60
Implemented a solution to the issue with the state of the text overlay checkbox in the mirador settings not affecting the presence of the text overlay #60

has been reviwed, needs a small code change before

-- https://github.com/Islandora/documentation/pull/2380
Add documentation for remotely-hosted media in Islandora #2380

Yamil needs to review

-- https://github.com/Islandora/islandora/pull/1093
Drupal 11.3 Update ManageMembersController in line with EntityController changes #1093

May need to fix the CI to see if tests pass


-- https://github.com/Islandora/controlled_access_terms/pull/154
fix: make seasonal EDTF dates display properly in item metadata #154

the submitter needs to submit updated code


-- https://github.com/Islandora/advanced_search/pull/78
added configuration option for collection search recursion #78

was merged

-- https://github.com/Islandora/controlled_access_terms/pull/150


Waiting for an updater from the submitter



1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)

-- https://github.com/Islandora/documentation/issues/1304
Tracing for debugging and performance management #1304


was set to stale and soemoen asked to keep it alive





1. Review of [mailing list](https://groups.google.com/g/islandora) 

Nothing to review.


1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora-Devops/isle-buildkit/pull/528
Make dockerhub descriptions GHA more generic [skip-release] #528

Needs a code review?
It will be merged, and I new PR can be put in if there is an issue.


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/222
OAI-PMH: add node canonical URL to <dc:identifier> #222

I think this PR may be waiting on the metadata group meeting in 2026.

-- https://github.com/Islandora-Devops/islandora-starter-site/pull/212



1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)

-- https://github.com/Islandora-Devops/isle-site-template/issues/122
Fix WSLv2 Bugs #122

Joe will try testing this on a Github Action runner on Windows 

-- https://github.com/Islandora-Devops/isle-buildkit/issues/472
Get rid of overriding convention for environment variables. #472

-- https://github.com/Islandora-Devops/isle-buildkit/issues/513
Update mysql commands to use mariadb #513



1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)

Nothing to review.

1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)

Nothing to review.

1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)



-- Talked about missing images

We talked that we need to reach out to the community to gelp folks get up to tag 6.x.x ASAP.

Josh offered to tweak this page 
https://islandora.github.io/documentation/installation/docker/site-template/updating/
to help people get 

our tags/images may be deletign every 90 days / 3 months

Yamil will provide feedback to Josh to update docs for those not on tag 6.

We will also reach out to the leadership group for guidance, for example how to best reach out to community about this change.





