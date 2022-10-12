## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don
* Seth
* Rosie 🪑
* Willow

## Attendees
* Rosie Le Faive (Chair)
* Seth Shaw
* Willow Gillingham
* Adam Vessey
* Annie Oelschlager
* Alexander O'Neill
* Isabella Nikolaidis (notes)

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. https://github.com/Islandora/Crayfish/pull/162
1. [PR Roundup- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+sort%3Aupdated-desc)
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes

## PR Roundup

https://github.com/Islandora/Crayfish/pull/162
* Rosie: Done by Akanksha at DGI and changes the way videos are created:
  * In homarus, instead of replying with a streamed response it applies a binary file response.
  * It does this so it can use faststart, will work better in players.
  * Question of porting it over to the 3.x version of Crayfish?
  * 3.x is pure symphony, no sylex(?) in there.
  * Are we developing them both at the same time?
  * Sounds like a bigger refactor based on Jared's comment.
* Seth: 3 is where all new stuff should be happening. We should port this. 
  * Difference btwn these two - don't think it will be hard to bring over into 3. There shouldn't be anything in here that would be impacted by that shift from 2 to 3. Should merge and port to 3.
* Rosie: Will leave a comment and merge.

https://github.com/Islandora/islandora/pull/897
* Alexander: Willow and I have been going back and forth because she was unable to reproduce the generating of the hOCR. 
  * Set up an ISLE-DC from scratch and was able to do it, verify steps, that hOCR stream was being added to media field.
* Willow: Could be my flavour of ISLE - Born-Digital base? Got the ocr eventually.

https://github.com/Islandora-Devops/isle-buildkit/pull/247
* Dependabot: Bumps [vm2](https://github.com/patriksimek/vm2) from 3.9.9 to 3.9.11.
* Rosie: Didn't break the build by changing a small amount of stuff in a yarn.lock file.
* Seth: yarn is composer for Node.
* Nigel: "looks like the build failures with this are due to the pull request originating from another repository I think we have actions locked down"

https://github.com/Islandora/islandora/pull/896
* Rosie: Errors show up in logs, and not neccessarily the fault of the batch object wizard.
* Adam: Page not found with the format stuff can happen.

https://github.com/Islandora/islandora-starter-site/pull/12
* Update Drupal.
* Rosie: All the exported configs come out in different orders at different times.
  * Adam mentioned something about schemas being more thoroughly defined to work better.
* Adam: drush moved down to 10.1.
* Rosie: Not intentional, it can be bumped once again?
  * Any reasons for having at 3? Security?
* Adam: Changed something with migration running timeouts.
* Adam: Things at the top level of those contexts. Unless they have updated their schema to reorder things recently.
  * Schema has label first.

Adam: https://github.com/Islandora/islandora/releases/tag/untagged-7802fd62bd77a9ec6f3c
* Draft islandora release in limbo.

https://github.com/Islandora/islandora_defaults/pull/75
* Alexander: Breakout mirador: removes mirador from islandora defaults.
  * Point release to make islandora_mirador module can exist alongside.
* Alexander to reach out on Slack for testers

https://github.com/Islandora-Devops/islandora-playbook/pull/232
* Rosie: Cleaning up comments in the vagrant file.
  * Haven't updated the islandora 8 base box, so removed the base box description.
* Merged! 

https://github.com/Islandora/documentation/pull/2179
* PR to fix an inconsistency — the make demo-install-profile command becomes make demo.
* Merged!

https://github.com/Islandora-Devops/isle-dc/pull/295
* Alexander: Wasn't able to re-create the problem reported here.
* Anyone ISLE based to try and reproduce?

## Issue Roundup

https://github.com/Islandora/islandora/issues/902
* Rosie: Is Features the right solution for Islandora Core Feature?

https://github.com/Islandora-Devops/isle-dc/issues/257
* Port 80 being used.
* Is there documentation needed to address this?

https://github.com/Islandora/documentation/issues/2180
* Feature request from Don, on adding mailbag support.
* Mailbag is a package for email preservation.

https://github.com/Islandora/documentation/issues/2178
* Isabella reuploading and to update issue ticket.

https://github.com/Islandora-Devops/isle-buildkit/issues/246
* Willow: Logging in FITS appears to be broken a whole bunch of log entries that are in the FITS docker.
* Seth has fixed this on his, to leave comment.
* Patch: https://github.com/asulibraries/isle-buildkit/commit/686cfccc06bd066d2478a4eff20e2d6c14e443fd.diff - can apply this to your buildkit, to fix logging error.

https://github.com/Islandora/documentation/issues/2181
* Flysystem URLs passed to derivative generation services. If an installation has fcrepo and Crayfish on one machine, and Drupal on another, the derivative for a file might go from machine A to B to A because of this configuration.
* Seth: Fix is essentially telling Crayfish, grab this from fedora not flysystem.
  * So you don't have to send items over the network when you don't have to.
  * The idea being that you could turn this on for just your video derivatives, for ex. it would be set in the action, triggered by the context.