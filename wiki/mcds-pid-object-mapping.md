---
type: concept
title: MCDS Object-to-PID Mapping
description: Which MCDS schema objects and array properties hold each priority PID (ORCID, ROR, DOI, RAiD), and which linked objects should carry PIDs for objects with no direct PID.
tags: [mcds, pid, schema, mapping, orcid, ror, doi, raid, research-administration]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-12-10T18:00:00+11:00
aliases: [MCDS PID mapping, MCDS schema objects and PID recommendations]
---
# MCDS Object-to-PID Mapping

**Summary**: Each core MCDS research administration object has a defined array property for its directly associated priority PID, and the guide lists which linked objects should carry PIDs for the objects with none (source: Guide for MCDS and the Australian PID Strategy.md).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

## Mapping table

| MCDS schema object | MCDS array property | PID |
| :--- | :--- | :---: |
| person | `personUniqueIDs` | [ORCID](orcid.md) |
| student | `studentUniqueIDs` | ORCID |
| graduate | `graduateUniqueIDs` | ORCID |
| staff | `staffUniqueIDs` | ORCID |
| organisation | `organisationUniqueIDs` | [ROR](ror.md) |
| researchAward | `researchAwardUniqueIDs` | [DOI](doi.md) |
| researchProject | `projectUniqueIDs` | [RAiD](raid.md) |
| researchOutput | `researchUniqueIDs` | DOI |
| researchResource | `researchResourceUniqueIDs` | DOI |
| party, researchApplication, researchData, researchOutcome, researchImpact | no direct association | none |

(source: Guide for MCDS and the Australian PID Strategy.md). How each PID is encoded is in [MCDS PID Schema Objects](mcds-pid-schema-objects.md).

## Per-object requirements

All property names below use the guide's JSONPath style (`@` is the object being described).

- **party subtypes (person, student, graduate, staff).** The unique-ID array must contain the associated ORCID. A party is conceptually a person or an organisation. Externals are `person` objects (source: Guide for MCDS and the Australian PID Strategy.md).
- **organisation.** `@.organisationUniqueIDs[]` should contain the ROR as an `organisationUniqueID`.
- **researchApplication.** No direct PID. Investigators (`@.chiefInvestigatorPartyID`, `@.investigatorPartyIDs[]`) must capture an ORCID. `@.administeringOrganisationID` must capture a ROR. Consider capturing a RAiD via `@.relatedEntities[]` to a researchProject.
- **researchAward.** `@.researchAwardUniqueIDs[]` must contain the award or grant DOI as a `researchIdentifier` (DataCite and Crossref provide award DOI types). `@.recipientPartyIDs[]` ORCID, `@.recipientOrganisationID` ROR, and `@.fundingContributions[].fromPartyID` / `toPartyID` organisations should capture a ROR. A RAiD can be linked via `@.relatedEntities[]`.
- **researchProject.** `@.projectUniqueIDs[]` may contain the RAiD. `@.projectLeadPartyID` and `@.participantPartyIDs[]` link to contributors (ORCID) and collaborating organisations (ROR). `@.administeringOrganisationID` links to an organisation (ROR). `@.awardID` links to researchAward objects (DOI).
- **researchOutput.** `@.researchUniqueIDs[]` should contain the output DOI. `@.publisher` links to an organisation (ROR). `@.projectID` links to a researchProject (RAiD). `@.contributors[].contributorID` links to contributors (ORCID). Contributor role (`@.contributors[].contributorRole.code`) and output type (`@.researchOutputType.code`) should preferably come from DataCite or Crossref types, indicated by setting `organisationName` to `"DataCite"` or `"Crossref"`.
- **researchResource.** `@.researchResourceUniqueIDs[]` should contain the resource DOI. `@.allocatedToProjectID` links to a project (RAiD) and `@.allocatedToAwardID` to an award (DOI). The administering organisation should be captured by a ROR, which may be obtained from the resource DOI. A researchResource can represent any resource association used to deliver research, including facilities, services and instruments.
- **researchData.** No direct PID. `@.projectID` links to a project (RAiD) and `@.relatedEntities[]` links to the outputs the data underpins (DOIs).
- **researchOutcome.** No direct PID. `@.projectID` links to a project (RAiD) and `@.outputIDs[]` holds the evidentiary output DOIs as `researchIdentifier` objects.
- **researchImpact.** No direct PID. `@.projectID` links to a project (RAiD).

(All bullets: source: Guide for MCDS and the Australian PID Strategy.md, section "MCDS Schema Objects and PID Recommendations".)

## Per-object implementation advice (selected)

- **People:** capture only verified ORCIDs. See [PID Information System Implementation](pid-information-system-implementation.md).
- **Awards:** record a DOI as the primary PID so local information can be verified against funder updates.
- **Projects:** record a RAiD as the primary PID, and be able to read, mint and update RAiDs.
- **Outputs:** expect a DOI for the full range of output types (publications, grey literature, reports, creative works, datasets and other artefacts).
- **Resources:** for instruments or services used by external collaborators, mint a DataCite DOI with `resourceTypeGeneral` set to `Instrument` or `Service`. Instruments should follow the PIDInst metadata schema.

## Related pages

- [MCDS PID Schema Objects](mcds-pid-schema-objects.md)
- [MCDS Rich Linking](mcds-rich-linking.md)
- [PID Information System Implementation](pid-information-system-implementation.md)
- [Funder PID Requirements](funder-pid-requirements.md)
- [MortarCAPS Higher Learning Data Standard (MCDS)](mcds-mortarcaps-higher-learning-data-standard.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351) (cited by the guide; not separately verified)
- [3] [PIDInst metadata schema (DataCite cookbook)](https://docs.pidinst.org/en/latest/datacite-cookbook/index.html) (cited by the guide)
