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
* Joe Corall 🪑
* Yamil Suárez📝
* Cary Gordon
* Annie Oelschlager
* Brian Gregg 
* Stephen Szenati
* Josh d'Entremont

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


-- https://github.com/Islandora/documentation/pull/2414
Update dependency zensical to v0.0.53
we left it open

-- https://github.com/Islandora/islandora/pull/1113
Fix Drupal 11.4 compatibility findings

Could use smoke testing, will help get us ready to Drupal 12
Annie will test.

-- https://github.com/Islandora/mirador-integration-islandora/pull/37
Update bump-dependencies

merged

we hope that this will lead to a "patch release"
"patch release" was created

-- https://github.com/Islandora/mirador-integration-islandora/pull/35
Lock file maintenance

Joe suggests that we should shut this off in Renovate, that autoamtically tries to autoamtically update NodeJS package-lock.json

We will ignore this PR for now as we think about this.

According to Google: "Renovate bumps the lock file to ensure your application actually uses the updated dependencies and stays secure. When a package manager (like npm, yarn, pnpm, or pip) installs dependencies, it references the lock file (e.g., package-lock.json or poetry.lock) to fetch the exact, frozen versions of both your direct and transitive (indirect) dependencies. If Renovate only changed your manifest file (like package.json), your local environment and CI/CD pipelines would completely ignore the new version because the old version remains locked."


1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)

-- https://github.com/Islandora/documentation/issues/2416
Evaluate DXPR theme

Instalation of DXPR was tricky, but has lots of GUI customization options.

Joe also created a sub theme here https://github.com/Islandora-Devops/islandora-starter-site/pull/257
There is also a related PR that touches advanced search https://github.com/Islandora/advanced_search/pull/98 for active search.

He had to separate logic that was part of older themes and/or advanced search module. 

The nature of DXPR is that it is very configurable, and Joe came up with a draft configuration of blocks, and he also touched adbanced search to also work with this new theme.



1. Review of [mailing list](https://groups.google.com/g/islandora) 

We talekd about joining CLIR.



1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora-Devops/isle-site-template/pull/157
Do not cause uninstalling pgsql/sqlite to fail install

merged

-- https://github.com/Islandora-Devops/islandora-starter-site/pull/252
Update relator types in linked agent configuration

we wnat to merge this.
merged.



1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)


Nothing to cover.



1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)

Nothing to cover.

1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)

Nothing to cover.

1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)



-- open topic: Github stacked PRs

https://docs.github.com/en/pull-requests/how-tos/stacked-pull-requests
https://github.blog/changelog/2026-07-30-stacked-pull-requests-are-now-in-public-preview/




