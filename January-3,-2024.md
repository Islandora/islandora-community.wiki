## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don
* Seth :memo:
* Annie 🪑
* Willow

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

*Meeting began without a note-taker.*

1. https://github.com/Islandora/islandora/issues/1003
    - Appears to be upstream issues causing them to fail. We should ignore functional JS tests until this is addressed.
    - Adam made [a PR to see if using the chrome driver might help resolve this](https://github.com/Islandora/islandora/pull/1004).
1. https://github.com/Islandora-Devops/islandora_demo_objects/pull/6
    - Used by the sandbox. Someone just need to run the workbench upload task. Alex asked how we could tell the sandbox to use it; to which Rosie responded it involves tagging releases and changing configs.
    - Seth will test using a separate build.
1. https://github.com/Islandora-Devops/isle-buildkit/pull/305
    - Doesn't resolve the issue enough for Josh d'Entremont to test.
    - Gavin is listed as a reviewer, so we should probably wait for him.
1. https://github.com/Islandora-Devops/isle-site-template/pull/28
    - Seth indicated he couldn't replicate, but this may not have been fully acurate. He will try again unless Josh d'Entremont beats him to it.

1. https://github.com/Islandora-Devops/islandora-playbook/issues/269
    - Rosie indicated that most of the playbook users have moved on to the newer Macs and can't use it anymore; should we deprecate it?
    - Seth indicated that the playbook is still the easiest way to do Crayfish development and so hesitates to abandon it.

1. https://github.com/Islandora-Devops/isle-dc/issues/371
    - Likely a local DNS issue.
    - Annie and Yamil will team up to figure out how to advise them.