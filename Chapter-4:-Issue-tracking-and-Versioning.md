Since a goal of the NAPCORE project is the harmonisation of the methodologies for carrying out National Body activities in the Member States, there is a need for reference architecture. Describing the architecture provides an opportunity to harmonise the management of datasets received by data providers as well as the compliance assessment processes. The development work on the National Body Reference Architecture began in 2023, the current version is a draft. 
The work on the National Body Reference Architecture will continue within NAPCORE and NAPCORE X. This involved collecting feedback and, if necessary, making changes to the current architecture draft. Changes in EU legislation may also be taken into account and result in the adaption of the architecture

# Issue and Feedback Tracking:
## Feedback

This is regular feedback to comment on National Body Reference Architecture, documents, and architecture views. It can be submitted as an issue in GitHub (Tag: Feedback).

A feedback are meant for documenting a proposed change by members of the NAPCORE community or external entities. Feedback should be received, recorded/initiated, analysed, addressed, replied and documented. If it leads to changes or updates, these fall at the responsibility of the National Baody Reference Architecture maintenance team.

A Feedback should follow this structure:

    Type of Comment: General, editorial, technical.
    Comments: The comment with justification is placed here.
    Proposed Change: How the comment should be resolved. / Including a picture or a link to online document.
    Observation: How the comment was resolved by the NRA team.

## Issue

A Issue request can be initiated on GitHub by using the given tags.
An issue description should follow this structure:

Template of the issue shall address (in reference to MS file issue):

    Issue name: composed of the problem description and scope identification
        [View / Type / Object Name] – as inserted by the user
        Short description
    Label assigned by user: Type of Comment (as inserted by user)
    Contents of the issue:
        Comments – initial comments from the filing user
        Proposed Change – initial proposal from the filing user.
    Content of the issue follow-up
        Observation: a sequence of comments to the issue ending with a resolution.

# Versioning:
For new releases of the NB Reference arhcitecture the following scheme will be used:

New versions will be released on purpose (e.g. new results from harmonisation procedure) fixing several issues, improvements and bugs at once, i.e. not every issue resolution will trigger new version release.
The versioning scheme will follow semantic versioning ([Semantic Versioning)](https://semver.org/)
* Given a version number MAJOR.MINOR.PATCH, increment the:
* MAJOR version when you make incompatible API changes
* MINOR version when you add functionality in a backward compatible manner
* PATCH version when you make backward compatible bug fixes
* Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format. (alpha [a], beta [b], release candidate [rc])
For more information see: https://semver.org/

The versioning scheme applies to architectural views (i.e., motivational layer, user needs, functional view, physical view, organizational view, etc.) and to a file itself. Only views that changed will have the version increased. Version on the level of architectural objects is date of change of the object (e.g date modified)