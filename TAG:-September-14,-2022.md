Zoom link: https://us02web.zoom.us/j/968367412

Host key can be found in the description of the TAG Slack channel.

## Attending: 

* Amy Blau
* Rosie Le Faive
* Don Richards
* Seth Shaw
* Luke Taylor
* Isabella Nikolaidis

# Agenda
 
* [LSAP document](https://docs.google.com/document/d/1luNwv9P19IGkka6ID27Il7xK4BTWV_Zbetridue997Y/edit?usp=sharing) for review. 
  * Comments on document are about linked [README](https://github.com/Islandora/islandora/wiki/Readme-template) and [TravisCI](https://github.com/Islandora/islandora/wiki/Developing-Tests-for-Islandora-Modules#getting-your-test-to-run-in-travis-ci) instructions. These were last updated in 2018, 2015. Are they still accurate?
  * LSAP is linked to/surfaced on [CONTRIBUTING.md](https://islandora.github.io/documentation/contributing/CONTRIBUTING/)
* [Deprecation Process](https://docs.google.com/document/d/1jgpTRxJOsp-i9Ig32mV7bEo4nYnQpqyV-XmGr6XyxRI/edit#)
 
# Meeting Minutes

[LSAP document](https://docs.google.com/document/d/1luNwv9P19IGkka6ID27Il7xK4BTWV_Zbetridue997Y/edit?usp=sharing) discussion

* Labs/Release language amended
  * Rosie: Original idea behind Islandora labs was having a repository with slightly less restrictive requirements in terms of how test coverage is needed.
* Packagist
  * Luke: If somebody adds you as a maintainer to any other thing in packagist, it allows you to add things in Islandora.
* Travis CI instructions are outdated. We use Github CI/Workflows for tests.

* Rosie: We require the presence of certain things before accepting software, ex. contributing tests, readme, composer.json
  * GPL Drupal V2: All needs to be tagged that as well if it relies on/uses Drupal. All Drupal themes, etc. Possibly installed profiles and things like that.

* Composer process missing from this document.
  * In your composer file the vendor would be islandora and then the module name.

* Person who is the owner needs to send communications to listserv.
  * "Owner" language to be followed up on.

* Voting in slack channel, can mirror voting process of ICC.
  * ICC asks committers.

* TAG meeting scheduled 2 weeks from now for further LSAP discussion and Deprecation cycle discussion 