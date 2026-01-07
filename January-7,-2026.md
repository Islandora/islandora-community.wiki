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
- Joe Corall 🪑
- Yamil Suarez 📝
- Tommy Keswick
- Seth Shaw
- Brian Gregg
- Cary Gordon 
- Stephen Szanati
- Annie Oelschlager
- Mitch MacKenzie
- Josh d'Entremont
- Adam Vessey
- Nat
- Kyle Huynh 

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

-- https://github.com/Islandora/advanced_search/pull/78
added configuration option for collection search recursion #78

No comments for that PR

-- https://github.com/Islandora/documentation/pull/2383
Bump pymdown-extensions from 10.0 to 10.16.1 #2383

May need other thigns bumped up so this works. May need someone to run this locally.


-- https://github.com/Islandora/islandora_mirador/pull/60
Implemented a solution to the issue with the state of the text overlay checkbox in the mirador settings not affecting the presence of the text overlay #60

Just waiting on Joe to review.



1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc%20-author%3Aapp%2Frenovate)

-- https://github.com/Islandora/advanced_search/issues/80
[BUG] Ajax facet checkboxes not working properly in latest code (2.2.1) #80

There is a descrepancy in what releases are available in drupal.org (2.2.1) versus [githib.com](https://github.com/Islandora/advanced_search/) (2.2.0)

Version 2.2.1 introduces a bug related to the ajax "spinner."

We have updated the release version on github.

Josh does not have an issue but will look into this bug.



1. Review of [mailing list](https://groups.google.com/g/islandora) 

Nothign to review.



1. [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/217
Update all non-major dependencies #217


Lots getting updated, need to review.
Now testing other PHP versions.

May skip updating "advanced search" in the short term

Annie said she could help test.


-- https://github.com/Islandora-Devops/isle-site-template/pull/98
Default dev to http. Replace dev/prod profiles with compose override file #98

There are lots of changes in here, and maybe we should split it into mutiple PRs.

Should we default to http and not https? This PR proposes that we avoid having to use things like mkcert on most people's machines. We can leverage docuemtnation and various warning to tell peopel they are still suing http and you are nto ready for being production.

Do we need new docs to match this PR? Yes

Do we need migration docs for those already running isle-site-template? Joe has some ideas for this.

Brian: http vs https is not just about security - it also impacts SEO "Google and other search engines give preference to HTTPS websites, so HTTP websites rank lower".  We should push (documentation wise) production sites to use https. See the following that lists pros/cons of using http and https: https://www.hostinger.com/tutorials/http-vs-https#


-- https://github.com/Islandora-Devops/isle-buildkit/pull/512
Fix php-fpm socket permissions #512

We wonder if this is related to newer version of macos? 

Merged





1. [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+NOT+%22Dependency+Dashboard%22+)


-- https://github.com/Islandora-Devops/isle-buildkit/issues/513
Update mysql commands to use mariadb #513

PR will be created for this issue.


1. [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)


1. [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)



1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)



- Tommy had some issues with an ubuntu 20 docker update and it broken traeffik 

https://islandora.slack.com/archives/CM6F4C4VA/p1763003552003659

Joe said that somone 3.6.2

Tommy did eventually went back to 3.5.6 and it worked again.

Joe said he isrunning Traffic 3.6.1 and docker 29.1.1 on Debien without issue.

- Tommy mentioned that the Composer patches got an update and there are new features. An advanteg of the new version of patches is that it will verify checksums, but it gave him issue with isle-site-template and the bind mounts used.
