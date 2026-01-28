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
- Josh d'Entremont
- Yamil Suarez 📝
- Cary Gordon 
- Annie Oelschlager
- Joe Corall 🪑
- Brian Gregg
- Seth Shaw
- Jordan Dukart
- Mitch MacKenzie
- Stephen Szanati
- Adam Vessey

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


-- https://github.com/Islandora/islandora/pull/1094
Fix IIIF config form for Drupal 11 and GitHub CI tests #1094

Had to update docker container from a an older repo called islandora_ci. In that repo there is a use of  "packages" 
"I opted to build Drupal docker images with different Drupal version and PHP version combinations"

https://github.com/Islandora/islandora_ci/

We need to have a reviewer. Also, we expect that this PR would still lead to a handful tests failing like 11.2, but that can be addressed after this PR is merged.

-- https://github.com/Islandora/controlled_access_terms/pull/154
fix: make seasonal EDTF dates display properly in item metadata #154

Submitter took the advice given and is ready to be reviewed.

-- https://github.com/Islandora/Crayfish-Commons/pull/70
we will skip for now.


-- https://github.com/Islandora/documentation/pull/2388
updated instructions for major buildkit version jumps #2388

merged


1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)


-- https://github.com/Islandora/documentation/issues/2390
Migrate Milliner from crayfish+alpaca #2390

-- https://github.com/Islandora/documentation/issues/2387
[DOCS] Reorganize the documentation #2387

We will talk about it in DC/DIG, looks promising.


-- https://github.com/Islandora/islandora/issues/1064
[FEATURE] [BUG] Language selection for Tesseract/text extraction #1064

It would be good to load up most if not all language packs by default. Maybe we can pick the 20 most spoken languages. Also it seems that to load all languages it may take about 800MB, and may only affect the Tesseract start up time.

List: https://tesseract-ocr.github.io/tessdoc/Data-Files-in-different-versions.html



2. Review of [mailing list](https://groups.google.com/g/islandora) 

There is a request to get interest in hosting an Islandora Camp.


3. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)




4. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)


-- https://github.com/Islandora-Devops/isle-buildkit/pull/533
Have dockerhub cleanup use same logic as ghcr cleanup [skip-release] #533

This changes the image management logic from Kotlin language to bash and to follow this algorithm 

"This PR has our dockerhub and GHCR docker image cleanup logic use the same bash scripts, replacing the kotlin plugin for dockerhub. The logic is:

* Always keep semver tags ([0-9]+\.[0-9]+\.[0-9]+ with minor/patch being optional)
* Always keep main tags
* Delete any other tags older than 90d
* Only issue DELETE API calls if --yolo flag is passed"

MERGED

-- https://github.com/Islandora-Devops/isle-site-template/issues/122
Fix WSLv2 Bugs #122

needs more work.


5. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)


6. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)


7. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)




## Open Questions

Annie had a question about Imagemagick sub commands "resize" versus another sub-command?

This is related to the merge PDF process/container. Resizing with compression is faster, but for Annie's colleague the output is too blurry. We may want to give folks some options to change the behavior of the merge PDF.
