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
- Annie Oelschlager  
- Yamil Suárez 🗒️ 
- Alexander O'Neill
- Rosie Le Faive
- Adam Vessey
- Jordan Dukart
- Josh d'Entremont
- Stephen Szanati
- Don Richards 🪑 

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

1) [PR Roundup for Islandora Org- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora/islandora/pull/1046
Was merged.

We spoke about how to be able to have packagist/composer recognize us as drupal/islandora, we have to use a gitlab repo to store our code. Though we prefer to keep our Github code repo as the main repo. For example, to do our CI/CD testing in Github which works well for us.
 
Here is how we set up the mirroring of our github commits into the gitlab repo that Drupal.org will use....

https://github.com/Islandora/islandora/blob/2.x/.github/workflows/gitlab-mirror.yml

Here is the gitlab home of Drupal.org controlled Islandora repo.
https://git.drupalcode.org/project/islandora



-- https://github.com/Islandora/islandora_mirador/pull/32
Waiting on Alex to fisnish working on it when he is able to. It has received early reviews already.


-- https://github.com/Islandora/islandora/pull/997
Test are failing after a rebase. We shoudl leave a commnet to tell them.


-- https://github.com/Islandora/documentation/pull/2336
Needs a reviewer.


2) [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+sort%3Aupdated-desc)


-- https://github.com/Islandora/documentation/issues/2338
Alex offered to look at one of the warning.

-- https://github.com/Islandora/documentation/issues/2337
This was brought up at today's tech call. We will delay making a decision, but we are leaning on removing the Vagrant related docks, since we expect few to use Ansible playbook with Vagrant currently.

3) Review of [mailing list](https://groups.google.com/g/islandora) 


-- https://groups.google.com/g/islandora/c/A26zpJrVIbA
This issue was resolved thanks to Rosie.

4) [PR Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc+)

-- https://github.com/Islandora-Devops/isle-buildkit/pull/348
Annie mentioned that ISLE-site-tempalte may also need to remove the docker-compose version line. 

Stil waiting on reviewers. Two peole had been sugegsted as reviewer so far.


-- https://github.com/Islandora-Devops/islandora-starter-site/pull/162
Annie found problems with this PR and isle-dc, and she added a new related new issue.

This is Annie's related issue...
https://github.com/Islandora-Devops/isle-dc/issues/401

"I was testing the Drush 13 pr for the starter-site and the update-settings.php make function is no longer working. When I removed that call and just use the same default_settings.txt and environment variables as the isle-site-template it worked. Perhaps this would be a good time to change this function to be more inline with how the isle-site-template implements the settings.php file."

Don shared his own issues with making changes to Drupal settings too, specially with permission issues.

We talked a bit about the different approaches of making changes to Drupal settings files between isle-dc and isle-site-template. That perhaps the isle-site-template approach is better, and it could be good for it to be moved to isle-dc.


-- https://github.com/Islandora-Devops/isle-dc/pull/400
Looking for reviewers.


5) [Issue Roundup for Islandora DevOps- Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Devops+sort%3Aupdated-desc+)


-- https://github.com/Islandora-Devops/isle-dc/issues/402
Rosie added a comment to this older issue. We are still not sure why this issue happens.



6) [PR Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora-Labs+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)

-- no recent PRs



7)  [Issue Roundup for Islandora Labs - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora-Labs+sort%3Aupdated-desc)


-- no recent issues



8) Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)

