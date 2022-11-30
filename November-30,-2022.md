## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. The hosting can be claimed by anybody with the host ID. The Host ID is in the header of the TAG slack channel.
* Time: Wednesday, 1:00pm Eastern Time US - [click to convert time zone!](https://dateful.com/convert/est-edt-eastern-time?t=13)
* Zoom link: https://zoom.us/j/97345581392
* Passcode: 919241
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don 
* Seth 
* Rosie

## Attendees


## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [PR Roundup- Link sorted by recently updated](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse+sort%3Aupdated-desc)
1. [Issue Roundup - Link sorted by recently updated](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+sort%3Aupdated-desc) * **note: we didn't get to any Issues last week, so please go back 14 days.**
1. Review of [mailing list](https://groups.google.com/g/islandora) 
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)
# Minutes


https://github.com/Islandora/islandora/pull/905
https://github.com/Islandora/islandora-starter-site/pull/27

Conversation including Rosie asking for clarification for what the purpose is.




https://github.com/Islandora/islandora/pull/913

No one yet volunteered to test.



https://github.com/Islandora/islandora/pull/912

Seth noticed similar errors.

Discussed that support for FileHash 1.x can probably be dropped in composer.


https://github.com/Islandora-Devops/isle-dc/pull/303
Dependabot updates.

Rosie and Don had looked at it.



https://github.com/Islandora/islandora_mirador/pull/14

Pat Dunlavey from BD agreed to test, assigned to review.



https://github.com/Islandora-Devops/islandora-playbook/pull/235'

Seth volunteered to test.



https://github.com/Islandora/islandora_mirador/pull/15

Seth Merged.


https://github.com/Islandora-Devops/islandora-sandbox/pull/18


https://github.com/Islandora/Crayfish/pull/170Big bump in doctrine coding standards dependency but should not affect anything.

https://github.com/Islandora/Crayfish/pull/170

Approved by Jared, Merged by Seth.



https://github.com/Islandora/islandora/pull/892

Updated since we last talked about it.

Willow raised concern about getting dimensions of TIFF files from File media, not directly related to this issue but improving IIIF generation is needed.

Willow will test.



https://github.com/Islandora/islandora/pull/909

Rosie working on it for about a week.

Jason commented approvingly. Requested re-review to Rosie.




https://github.com/Islandora/controlled_access_terms/pull/89



Willow asked if you can group terms together like Creator, Artists, etc.

It appears that this is possible.


Willow Volunteered to test since she's working on a similar requirement.


## Issue round-up



https://github.com/Islandora/documentation/issues/1461

Jordan asked for Stack trace, mentioned that Jared put in a fix to check for ActiveMQ being up.  THis may be able to be closed.

Alexander mentioned encountering ActiveMQ being down and no white screen.

Adam mentioned this as likely having fixed it: https://github.com/Islandora/islandora/pull/868


https://github.com/Islandora-Devops/isle-buildkit/issues/262

Talked about this last week.

https://github.com/Islandora/documentation/issues/2189

Can be closed, posted incorrectly.

## Mailing list / Other topics

A question about whether you can run multiple migrate / ingest jobs at once. Opinion is that this is possible but you should monitor the system performance when doing so.
