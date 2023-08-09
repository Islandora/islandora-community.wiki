* Time: Every second Wednesday of the month, [**3:00pm Eastern Time US**](https://dateful.com/convert/est-edt-eastern-time?t=15)
* Zoom link: https://us02web.zoom.us/j/968367412

Host key can be found in the description of the TAG Slack channel.

## Attending: 
* Rosie Le Faive
* Seth Shaw
* Willow Gillingham
* Amy Blau
* Luke Taylor
* Josh d’Entremont
* Yamil Suárez
* Jessica Colati
* Josh Badal
* Annie Oelschlager
* Rebecca Power (notes)

# Agenda
 
* Add action items from previous meetings 
  * Interest Group updates?
  * Islandora Events?
* Modules on Drupal.org (moved to September meeting)
  * overview of mirroring mechanism
  * routine to create releases on Drupal.org
  * recommendation to require `islandora/islandora` vs `drupal/islandora`
* Managing the [Committers List](https://islandora.github.io/documentation/contributing/committers/)
* Planning for Islandora 3.x
  * Making a new 3.x branch
* LSAP proposal: Islandora Mirador Integration
    * code: https://github.com/roblib/mirador-integration-islandora
    * proposal: https://groups.google.com/g/islandora/c/GgLAZ2wKgGM
* Add standing item for LSAP requests to agenda?
* TAG role in future strategic planning?
* IF Open Meeting TAG Issue 1481: a bug related to large ingests (talk about it if it’s still an issue?)

# Meeting Minutes
* Node Media Discussion
    * Reversing the node media relationship. 
    * DIG discussed the various standards like OAIS and PCDM. This breaks these models so we need to have a standards-based discussion. 
    * Seth: instead of switching directionality, discard nodes and use media like it’s intended. 
    * Rosie: likes the idea of making media the primary entity of preservation and stuff. Media would have so much metadata on it it would be beneficial.
    * Amy: how does this fit with the bigger changes happening through the roadmap? How would this affect people’s current sites?
    * Moving to media as the center of description would be a massive change for existing sites; reversing the relationship would be a significant but much smaller change–a major version bump.
    * Luke re IPTs: Restrictions from PCDM on the data model can be enforced as stand alone modules if they are are found to be necessary
        * E.g. PCDM does not allow files to belong to multiple entities
        * The mapping of content types and fields in Drupal to PCDM types and relationships in RDF will remain primarily in config. Some mappings will be defined in config as we will be moving away from the current model in which the PCDM fileOf relationship has a direct analogy in Drupal.
        * Restrictions from PCDM on the data model can be enforced as stand alone modules if they are are found to be necessary
        * E.g. PCDM does not allow files to belong to multiple entities
    * Amy: concerns about changes right now with the most recent migration and change to Drupal 10. When is the best time to work on this problem?
    * Seth: Need to determine the primary vision and goals first and then move forward with the technical side. 
    * Rosie to give Kirsta the request to see something about this written up that TAG can react to. Can plan to have this as part of an Open Meeting so the community can respond. 
* TAG to be involved in future strategic planning.
* LSAP proposal: Islandora Mirador Integration
    * code: [https://github.com/roblib/mirador-integration-islandora](https://github.com/roblib/mirador-integration-islandora)
    * proposal: [https://groups.google.com/g/islandora/c/GgLAZ2wKgGM](https://groups.google.com/g/islandora/c/GgLAZ2wKgGM) 
    * Needs a licence
* Managing the Committers List
    * Rosie: Can we send out a message to everyone we haven’t seen for a year to ask if we can move them to the Emeritus List? Yes.

# Action Items
