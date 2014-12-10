# Version 2.1.1

- [x] Bug fix release for InaSAFE 2.1
- [x] @ismailsunni to backport fixes from develop
- [x] @ismailsunni to maintain a changelog of all fixes backported

**ETA: Mid October**


# Version 2.2

- [x] Transition to SCRUM like workflow 
- [x] Metadata standardisation part 1 (use same system as IF metadata for processing tools, IF parameters, impact summary etc.)
- -- Wizard for function driven analysis - **deferred to version 2.3**
- [X] Support for user defined analysis extent by bounding box
- [X] Proposal  / prototype for refactored core
- [x] Release updated version of Realtime
- [x] Categorical impact function
- [x] Support for user input to minimum needs

**Feature freeze**: End October

**Post QA & docs release**: End November

# Version 3.0

- [ ] Proposal  / prototype for refactored core
- [ ] Metadata standardisation part 2 (Charlotte et al. complete review and update of metadata in collaboration with kartoza).
- [ ] Wizard for function driven analysis - **deferred from version 2.2**
- [ ] Wizard for data driven analysis
- [ ] Support for user defined analysis extent by bounding box - save and load extents
- [ ] Scoping / RFC for people in buildings (led by Charlotte / Dika) & comments on feasibility from Kartoza team.
- [ ] Scoping / RFC for Land Cover impact (led by Fredy)
- [ ] Scoping / RFC for Tsunami impact - symbology, do we want impact on buildings and roads (led by Charlotte) - Possibly postpone to 3.1
- [ ] Initial implementation of realtime Django APP (with pager style reporting)
- [ ] Soft coding attribute selection for exposure and hazard data

**Feature freeze**: End December

**Post QA & docs release**: End January 2015

# Version 3.1

- [ ] Transition user map to Django based app to cater for extended requirements from Kristy.
    * Event map (symbolised differently for past and upcoming events)
    * User map (self registration of users) with 4 roles:
       * User
       * Mapper
       * Trainer
       * Developer
    * Merge attendees from training into user db?
    * Underlay of hazards and project areas (for future) 
- [ ] Support for user input to minimum needs(already started in 2.2), post processors and aggregation layers 
- [ ] Land cover impact function implementation
- [ ] Tsunami impact function
- [ ] Scoping / RFC for generic impact functions
- [ ] Initial InaWARE / PDC integration requirements specification

**ETA**: End Feb 2015

**Post QA & docs release**: End March 2015

# Version 3.2

- [ ] Support for generic impact functions
- [ ] Improved raster resampling implementation
- [ ] Scoping / RFC for network analysis on OSM roads (led by Tim)
- [ ] Initial InaWARE / PDC integration (using Django app from milestone 2.3)


**ETA**: End April 2015

# Version 3.3

- [ ] People in buildings impact function support
- [ ] Network analysis with OSM road data to link affected people to IDP's / evacuation routes
- [ ] Extension to PDC / InaWARE support (automatic publishing of realtime reports to InaWARE)
- [ ] Maintenance and extension of realtime system
- [ ] Full documentation revision

**ETA**: End June 2015