---
type: "summary page"
title: Guide for MCDS and the Australian PID Strategy
description: A guide (v0.1, 13 November 2026) explaining how the five Australian priority PIDs should be represented in MCDS v2.1.1 schema objects and properties, with implementation advice and funder requirements.
resource: ../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md
tags: [mcds, pid-strategy, orcid, ror, doi, raid, igsn, schema, research-administration, funder-requirements]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-12-10T18:00:00+11:00
---
# Guide for MCDS and the Australian PID Strategy

This guide (version "MCDSv2.1.1 / Guide v0.1", dated 13 November 2026, copyright ARDC and Lyle Winton, released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/)) explains how the [MortarCAPS Higher Learning Data Standard (MCDS)](mcds-mortarcaps-higher-learning-data-standard.md) can align with the [Australian National PID Strategy](australian-national-pid-strategy-2024.md). It covers how the five prioritised PIDs ([ORCID](orcid.md), [ROR](ror.md), [DOI](doi.md), [RAiD](raid.md) and [IGSN](igsn.md)) should be encoded in MCDS schema objects and properties, gives implementation advice for information systems, and quotes the related ARC and NHMRC requirements. The source is also available as a PDF: [Guide for MCDS and the Australian PID Strategy.pdf](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.pdf) (same content, not separately ingested).

In summary, a PID in MCDS is a structured schema object (not a text string), each research entity stores only the PID that directly represents it, and all other PIDs are reached by following internal-ID links between MCDS records.

**Sources**:
- [Guide for MCDS and the Australian PID Strategy.md](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [Guide for MCDS and the Australian PID Strategy.pdf](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.pdf) (same content as the markdown source)

## Headlines

- **A PID in MCDS is an object, not a string.** ORCID, RAiD and DOI use an `entityUniqueID` object, ROR uses an `organisationUniqueID` object, and DOIs are wrapped in a `researchIdentifier` object as of v2.1.1. See [MCDS PID Schema Objects](mcds-pid-schema-objects.md).
- **Each core MCDS object maps to one priority PID.** ORCID applies to person, student, graduate and staff, ROR to organisation, DOI to researchAward, researchOutput and researchResource, and RAiD to researchProject. See [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md).
- **Records store only the PID that directly represents them.** Associated PIDs sit in the linked MCDS records and are found through internal IDs. See [MCDS Rich Linking](mcds-rich-linking.md).
- **Four objects have no direct priority PID.** researchApplication, researchData, researchOutcome and researchImpact link to objects that carry PIDs instead.
- **Interoperable values are prescribed.** `systemID` must be "ORCID", "RAiD" or "DOI", identifiers should carry their URI prefix, and ROR uses `organisationUniqueIDType` "ROR".
- **Only verified ORCIDs should be captured.** The guide says ORCIDs should not be entered manually, and that capturing a verified ORCID or DOI first lets systems populate local metadata. See [PID Information System Implementation](pid-information-system-implementation.md).
- **Institutions should check before minting a RAiD.** An institution should not assume it is the sole authority for a project RAiD and should read existing RAiD metadata before updating it.
- **Funders increasingly require PIDs.** The ARC and NHMRC requirements quoted in the guide cover ORCIDs, RORs, DOIs and RAiDs. See [Funder PID Requirements](funder-pid-requirements.md).
- **Projects are the hub for linking.** The guide recommends projects link to awards as the primary link, with outputs and resources linking back via the project.
- **ROR, DataCite and Crossref values in some examples scope a format, not an association.** They show who maintains a property's definition and are not a National PID Strategy requirement. See [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md).
- **IGSN is not referenced in MCDS yet.** It is one of the five priority PIDs, but the guide only notes that IGSN maps onto DataCite DOIs.

## Things

- Organisations: Australian Research Data Commons (ARDC), MortarCAPS, Australian Research Council (ARC), National Health and Medical Research Council (NHMRC), Medical Research Future Fund (MRFF), ORCID, ROR, DataCite, Crossref, DOI.org, InfoCAPS.
- Places and systems: InfoCAPS schema explorer (https://infocaps.mortarcaps.org/definitions), Sapphire (NHMRC grants system).
- Numbers: 5 priority PIDs; MCDS version 2.1.1; guide version 0.1; guide date 13 November 2026; ARC ORCID requirement for NCGP grants opening after 1 July 2026; ARC Open Access Policy version 2026.1; the ARC ROR is https://ror.org/05mmh0f86.
- Concepts: entityUniqueID, organisationUniqueID, researchIdentifier, rich linking, JSONPath query syntax (RFC 9535), minting, custody of a DOI, registration agency, scoped property definitions, PIDInst, `resourceTypeGeneral`.
- Schema objects: party, person, student, graduate, staff, organisation, researchApplication, researchAward, researchProject, researchOutput, researchResource, researchData, researchOutcome, researchImpact.
- Files: `common-types.schema.json`, `parties.schema.json`, `researchadmin.schema.json`, `reference/International/research-identifier-types-refdata-v1.0.0.json`, and the sample `MCDSv2.1.1/samples/research-sample.json`. The MCDS v2.1.1 package includes the JSON Schema files and sample files, and MortarCAPS member organisations can download them from the InfoCAPS site, so no copy is held in `raw/`.

## Citations

- [1] [Australian National Persistent Identifier Strategy](https://doi.org/10.5281/zenodo.10656275)
- [2] [Australian Research Council's (ARC) Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)
- [3] [NHMRC and MRFF Open Science Policy](https://www.nhmrc.gov.au/about-us/resources/nhmrc-and-mrff-open-science-policy)
- [4] [ARC Open Access Policy, version 2026.1](https://doi.org/10.83116/wx45-pr70)
- [5] [NHMRC Persistent Identifiers Action Plan](https://www.nhmrc.gov.au/research-policy/research-quality/nhmrc-persistent-identifiers-action-plan)
- [6] [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351)
- [7] [MortarCAPS Higher Learning Data Standard (MCDS)](https://www.mortarcaps.org/the-standard/)
- [8] [InfoCAPS schema explorer](https://infocaps.mortarcaps.org/definitions) (login required)
- [9] [Guide for MCDS and the Australian PID Strategy (markdown source)](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [10] [Guide for MCDS and the Australian PID Strategy (PDF)](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.pdf)

External references (items 1 to 6) are cited as listed in the source. They have not been separately verified or ingested into this wiki.

## Content

---

# Guide for MCDS and the Australian PID Strategy

|   |   |
| ---- | ------- |
| ***Date:*** | 13 November 2026 |
| ***Version:*** | MCDSv2.1.1 / Guide v0.1 |
| ***Rights:*** | https://creativecommons.org/publicdomain/zero/1.0/ |
|               | Copyright © 2026 Australian Research Data Commons, Lyle Winton. |


The purpose of this document is to provide guidance on how the [MortarCAPS Higher Learning Data Standard (MCDS)](https://www.mortarcaps.org/the-standard/) can align with the [Australian National Persistent Identifier Strategy](https://doi.org/10.5281/zenodo.10656275), in particular, how the 5 prioritised PIDs should be implemented within the MCDS schema objects and properties.

Most MCDS links in this document reference the schema explorer on the InfoCAPS site. Log in to the [InfoCAPS site](https://infocaps.mortarcaps.org/definitions) first so the links work correctly.


## Priority Research PIDs

The Australian National Persistent Identifier (PID) Strategy focuses on 5 priority PIDs: ORCID, ROR, DOI, RAiD, and IGSN. These PIDs are internationally recognised and represent first-class concepts in the research sector. And their use is an increasing requirement in Australian research. They enable unambiguous and persistent identification across boundaries such as organisations and jurisdictions, which is crucial in research collaboration. They enable identification beyond project boundaries and over long periods of time, which enables the measurement of long term outcomes and the impact of research investment. The links between PIDs build a more complete record of researchers and research over time, and links often enable the verification of information, acting as publicly visible trust markers.

The following are high-level descriptions of the specific PIDs relevant to MCDS systems:
- **ORCID** - the leading global PID that captures the long-term track record of researchers (and research students), their affiliations, activities and significant outputs. ORCID records act as transferable academic profiles, where institutions, publishers and funders can contribute verified information. Having an ORCID is an emerging requirement of research funding bodies.
- **ROR** - the global standard for unambiguously identifying research organisations. Significant funding, intellectual property, support and infrastructure are provided by collaborating organisations to many research strategies and to many projects. RORs help organisations identify external research outputs they have contributed to, identifying significant outcomes, impact, and high-value collaborators. Such business intelligence is essential for internal and external reporting, investment analysis, policy analysis, and decision making.
- **DOIs** (inputs and outputs) - the global standard for identifying and citing research assets that are produced (outputs) or are built upon (inputs), such as creative works, knowledge assets and digital assets. These enable the persistent and consistent citation and discovery of these assets, as one of the standard measures of the future impact of any research activity. They also enable the retention of, and access to, these assets and records of integrity over time.
- **DOIs** (awards and instruments) - the emerging identifier for other inputs to research, such as awards, funding, necessary instruments and facilities, all recognised as crucial for specific research.
- **RAiDs** - the emerging global standard for representing a research activity or project, acting as a historical and evolving metadata profile of that activity. These allow the recognition of all contributors, participating organisations, all funding and infrastructure contributions, linking them to every output, and subsequent projects, including those occurring long after the project's official completion. Unlike publications and output DOIs, these stand as correctable records of recognition and contributions, that continue to link to the eventual impact resulting from any activity.

**IGSNs** (International Generic Sample Numbers) are an international standard for identifying research physical samples. While these are one of the five priority PIDs in the Australian National PID Strategy, these are not referred to within the MCDS standard at this point.

**Key References**
- [Australian National Persistent Identifier Strategy](https://doi.org/10.5281/zenodo.10656275)
- [Australian Research Council's (ARC) Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)
- [The National Health and Medical Research Council (NHMRC) and Medical Research Future Fund (MRFF) Open Science Policy](https://www.nhmrc.gov.au/about-us/resources/nhmrc-and-mrff-open-science-policy)
- [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)


## Priority Research PIDs in MCDS Schema Elements

A PID in the MCDS schema is not just a string or text literal property. A PID is represented as an MCDS schema defined [entityUniqueID](#entityuniqueid) object, [organisationUniqueID](#organisationuniqueid) object, or [researchIdentifier](#researchidentifier) object. And there are a number of schema defined objects that should have a direct and 1-to-1 association with a PID (see the table below). While a 1-to-1 association with these priority PIDs is required, objects can generally have multiple other unique identifiers, so the MCDS schema stores all unique identifiers within an array property.

| MCDS schema object                                 | MCDS array property         | ORCID | ROR   | DOI   | RAiD  |
| :------------                                      | :----------------           | :---: | :---: | :---: | :---: |
| [party](#party-person-student-graduate-staff)      | see subtypes (person etc.)  |       |       |       |       |
| [person](#party-person-student-graduate-staff)     | `personUniqueIDs`           |  YES  |       |       |       |
| [student](#party-person-student-graduate-staff)    | `studentUniqueIDs`          |  YES  |       |       |       |
| [graduate](#party-person-student-graduate-staff)   | `graduateUniqueIDs`         |  YES  |       |       |       |
| [staff](#party-person-student-graduate-staff)      | `staffUniqueIDs`            |  YES  |       |       |       |
| [organisation](#organisation)                      | `organisationUniqueIDs`     |       |  YES  |       |       |
| [researchAward](#researchaward)                    | `researchAwardUniqueIDs`    |       |       |  YES  |       |
| [researchProject](#researchproject)                | `projectUniqueIDs`          |       |       |       |  YES  |
| [researchOutput](#researchoutput)                  | `researchUniqueIDs`         |       |       |  YES  |       |
| [researchResource](#researchresource)              | `researchResourceUniqueIDs` |       |       |  YES  |       |
| [researchApplication](#researchapplication)        | no direct association       |       |       |       |       |
| [researchData](#researchdata)                      | no direct association       |       |       |       |       |
| [researchOutcome](#researchoutcome)                | no direct association       |       |       |       |       |
| [researchImpact](#researchimpact)                  | no direct association       |       |       |       |       |

Many of the schema objects above have links to other schema objects, and consequently have links to other PIDs. One example is a staff member (ORCID) associated with multiple projects (RAiD), or a project having multiple associated staff. Another example is a research project (RAiD) that has multiple publications and research outputs (each with a DOI), or a research award (DOI) with multiple associated people (each with an ORCID). So for many objects, the advice and requirements below cover multiple PIDs.


## Rich Linking

In MCDS, it is expected that, given a research entity, links to other entities can be identified easily. Similarly, within the National PID Strategy, it is important that a PID (directly representing a research entity) accurately links to other associated PIDs, to build a more complete record of Australian institutions, researchers and research over time. For example, an ORCID directly represents a researcher, and that researcher's ORCID profile has greater value if it accurately reflects their affiliation history and status, the grants they have been awarded, their project activities, their published journal articles and their non-traditional research outputs.

In practice, the PID that directly represents an MCDS entity should be stored within the MCDS record. For example, a staff record should contain an ORCID. Associated PIDs are not stored within that record, as they are held in the linked MCDS entities. (Each MCDS record links to associated MCDS entities through properties or arrays that hold internal IDs.)


### A Worked Example of Linking

Consider the scenario of a project that has many outputs and involves many people. The MCDS schema representation would consist of:
- a single [researchProject](#researchproject) object that contains a RAiD which is represented by an [entityUniqueID](#entityuniqueid) object within the `projectUniqueIDs` array property
  - the `relatedOutputIDs` array property within the [researchProject](#researchproject) object is populated with the internal ID of each associated [researchOutput](#researchoutput) object
  - the `projectLeadPartyID` property and the `participantPartyIDs` array property within the [researchProject](#researchproject) object are populated with the internal ID of each associated [staff](#party-person-student-graduate-staff), [student](#party-person-student-graduate-staff), or [person](#party-person-student-graduate-staff) object
- multiple associated [researchOutput](#researchoutput) objects each contain a DOI which is represented by a [researchIdentifier](#researchidentifier) object within the `researchUniqueIDs` array property
- multiple associated [staff](#party-person-student-graduate-staff), [student](#party-person-student-graduate-staff), or [person](#party-person-student-graduate-staff) objects each contain an **ORCID** which is represented by an [entityUniqueID](#entityuniqueid) object within the appropriate array property (see the table above)

The PID representation in parallel would consist of:
- a single **RAiD** that represents the research project
- multiple **DOIs** that represent each published work or non-traditional output (e.g. data, reports, presentations)
- in **RAiD** metadata the [relatedObject](https://metadata.raid.org/en/latest/core/relatedObjects.html) array property is populated with the **DOI** of each associated published work and output
- in **RAiD** metadata the [contributor](https://metadata.raid.org/en/latest/core/contributors.html) array property is populated with the **ORCID** of each associated person
- in **ORCID** metadata the [memberships](https://support.orcid.org/hc/en-us/articles/360014612593-Metadata-in-the-Membership-Service-and-Editorial-sections) section is where a **RAiD** associated with a researcher's profile can be listed

Further PID and MCDS links, indirectly related to the project, are to be expected in such a scenario but are not included in the above example for brevity.


## MCDS, PIDs, and Information Systems

While information systems and implementation are not the primary concern of MCDS, MCDS and the National PID Strategy share the goal of making information systems more interoperable. The National PID Strategy is additionally concerned with the quality, completeness and availability of that information, so advice on systems and implementation is included within this guide. Advice is primarily sourced from the [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351) that was co-developed by the Institutions Stakeholder Action Group of the Australian National PID Strategy.

An information system may obtain some of its source-of-truth information from PID metadata. Other information systems may be required to hold and maintain the source-of-truth information that is used to populate PID metadata. Information System implementers should be aware of a few different scenarios and typical examples:
- Internal source information, internally managed, that is used to maintain a PID or write to PID metadata - examples include: institutionally maintained project RAiDs; institutionally updated ORCID profiles; institutional repositories that publish outputs or dataset with minted DOIs; or institutional facility registers that publish instruments with minted DOIs.
- Externally sourced information, obtained from PID metadata, and the PID is recorded as a persistent reference. Source information can be periodically updated/checked using the PID metadata - examples include: externally awarded grant DOIs; externally led project RAiDs; or researcher ORCID profiles used to collect new publications.
- Internal source information, internally managed, with an associated but externally managed PID, and the PID is kept as a persistent reference - examples include: research outputs with an associated DOI created by a publisher; records relating to external organisations with associated RORs. (In this scenario there is often little overlap between administrative data and PID metadata, or PID metadata is unlikely to change so systematic checking is not required.)

In general, capturing an associated PID for core information system records can reduce manual data entry, increase data accuracy and prevent duplicate records. PIDs also ensure researchers and external collaborators can be tracked across applications, awards, projects, outputs and resource usage.


## MCDS Schema Objects and PID Recommendations

The following sections relate to specific JSON Schema defined objects and files. These are found within downloadable copies of the MCDS schema that can be obtained from the [InfoCAPS site](https://infocaps.mortarcaps.org/). Most references to schema elements will also link to the corresponding schema explorer page on the InfoCAPS site, for example the [entityUniqueID](https://infocaps.mortarcaps.org/definitions/entityUniqueID) page, providing easy access to the Relationship Graph and Schema File Viewer. To use the schema explorer links, log in to the InfoCAPS site first.

To refer to specific properties and nested objects within a relevant schema object, [JSONPath query syntax](https://www.rfc-editor.org/info/rfc9535/) has been used, for example `@.entityID`. The `@` notation refers to the current node, and in this document refers to the MCDS schema object being addressed.


### **entityUniqueID**
**Source**: common-types.schema.json

In MCDS an identifier is often encoded as an [entityUniqueID](https://infocaps.mortarcaps.org/definitions/entityUniqueID) object. This object type will be used to store **ORCID**, **RAiD**, and **DOI** identifiers. (See the next section [organisationUniqueID](#organisationuniqueid) for encoding of **ROR** identifiers.) To ensure interoperability, the following values should be chosen when representing these PIDs:
- `@.systemID` is the determining interoperable type, and must be set to either `"ORCID"` or `"RAiD"` or `"DOI"`
- `@.entityID` must be set to the identifier string, recommended with the URI prefix `"https://orcid.org/"` or `"https://raid.org/"` or `"https://doi.org/"`
- `@.isExternalID` should be set to `true`
- `@.organisationUniqueID.organisationID` should be one of `"ORCID"` or `"RAiD"`, or `"https://www.crossref.org"` or `"https://datacite.org"` for DOI
- `@.organisationUniqueID.organisationUniqueIDType` should be set to `"Global Research Registry"`

**Note**: As of MCDS v2.1.1 **DOI** identifiers will always be captured as an `entityUniqueID` within a [researchIdentifier](#researchidentifier) object.


### **organisationUniqueID**
**Source**: common-types.schema.json

In MCDS organisation identifiers are encoded as an [organisationUniqueID](https://infocaps.mortarcaps.org/definitions/organisationUniqueID) object. This will be used to store **ROR** identifiers. To ensure interoperability, the following values should be chosen:
- `@.organisationUniqueIDType` is the determining interoperable type, and must be set to `"ROR"`
- `@.organisationID` must be set to the ROR identifier string, with the prefix `"https://ror.org/"`


### **researchIdentifier**
**Source**: researchadmin.schema.json

In MCDS v2.1.1 an identifier is often encapsulated as a [researchIdentifier](https://infocaps.mortarcaps.org/definitions/researchIdentifier) object. To ensure interoperability, the following values should be chosen:
- `@.identifier` property is the encapsulated identifier as an [entityUniqueID](#entityuniqueid) object
- `@.researchIdentifierType` property values should be chosen from the list of international types, found in the file `reference/International/research-identifier-types-refdata-v1.0.0.json`


### **party, person, student, graduate, staff**
**Source**: parties.schema.json

Within the context of research administration, parties (persons and organisations) are significant entities that must be accurately and persistently identified, within administrative records, over time and across organisational boundaries. PIDs address this problem. It's worth noting that in research, relevant parties are not always local staff or students, and are often collaborators from other organisations. Parties can sometimes hold significant roles such as chief investigators, partner investigators, project leads, contributors, primary and contractual contacts. Recording these links is crucial for evidence of research integrity and of collaborative contributions. The linking of students to specific research records is also important, whether they are undertaking a solo project as part of a higher-degree, or whether they are contributing to larger projects, awards, or outputs.

In MCDS a [party](https://infocaps.mortarcaps.org/definitions/party) is conceptually either a person or an organisation. Subtypes include [staff](https://infocaps.mortarcaps.org/definitions/staff), [student](https://infocaps.mortarcaps.org/definitions/student), [graduate](https://infocaps.mortarcaps.org/definitions/graduate), and [person](https://infocaps.mortarcaps.org/definitions/person) for externals. The value of a `@.partyID` or the equivalent ID properties for each party subtype (e.g. `@.personID`), could potentially be a globally unique identifier, however it is more likely to be a unique identifier in the context of the organisation. MCDS only requires it to be unique within the context of the message. The party subtypes listed here support a unique-ID array which must contain an associated ORCID as an [entityUniqueID](#entityuniqueid) object. The appropriate arrays are:
- for [person](https://infocaps.mortarcaps.org/definitions/person) use the array `@.personUniqueIDs[]`
- for [student](https://infocaps.mortarcaps.org/definitions/student) use the array `@.studentUniqueIDs[]`
- for [graduate](https://infocaps.mortarcaps.org/definitions/graduate) use the array `@.graduateUniqueIDs[]`
- for [staff](https://infocaps.mortarcaps.org/definitions/staff) use the array `@.staffUniqueIDs[]`

**Implementation Advice**:
- For institutional systems and workflows it is crucial to capture the ORCIDs of individuals involved in research. ORCIDs prevent duplicate data in information management systems, ensure internal researcher activities can be tracked (even across multiple appointments or affiliations), and allow external collaborations with individuals and institutions to be tracked (across all applications, awards, projects and outputs).
- Systems and workflows should only collect authenticated or verified ORCID IDs, that is, ORCIDs that have been verified by the owner who has authenticated using the ORCID system, or ORCIDs that have been verified by other organisations (e.g. funding bodies, publishers). ORCIDs should not be manually entered.
- To greatly reduce the need for administrative data entry and record linking, capture a verified ORCID first and then use the ORCID metadata to automatically populate local metadata and record links. This is not only faster but can reduce data entry errors.
- For staff and students (depending on local policy), ORCIDs should be made visible on profile systems, expert directories, project and funded activities pages, and in repositories of research outputs, and embedded in metadata for similar machine-readable interfaces. This will aid researchers and collaborators to properly attribute an institution and their researchers.
- For staff and students (depending on local policy), organisations should be able to write verified information (such as employment, education, awards, projects, outputs) back to their researchers' ORCID profiles, with the organisation listed as the trusted source. This signals to external organisations that a researcher's track record has been verified and their profile can be trusted.
- For more information see the [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351), section "Recipe - Researcher Profiles and ORCID".

**Related Requirements**:
- "for all newly awarded NHMRC grants, CIAs must have a valid ORCID recorded in their Sapphire profile to be eligible to hold NHMRC-funded grants" -- [NHMRC and MRFF Open Science Policy](https://www.nhmrc.gov.au/about-us/resources/nhmrc-and-mrff-open-science-policy)
- "The ARC will require ORCIDs to be supplied for named personnel on successful NCGPs grants that open after 1 July 2026" -- [ARC's Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)
- "The ARC will request named personnel supply their ORCID when applying for ARC grants." -- [ARC's Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)
- "Metadata for all research outputs arising from ARC funded research must be openly accessible in an institutional repository... Metadata must include: Author(s) and their ORCIDs; ..." -- page 4, [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)
- "Transition to all CIs requiring an ORCID, first for grantees, then all applicants (Future)" -- [NHMRC Persistent Identifiers Action Plan](https://www.nhmrc.gov.au/research-policy/research-quality/nhmrc-persistent-identifiers-action-plan)
- "Collect data from ORCID records of funded researchers to track relevant research outputs (Future)" -- [NHMRC Persistent Identifiers Action Plan](https://www.nhmrc.gov.au/research-policy/research-quality/nhmrc-persistent-identifiers-action-plan)

### **organisation**
**Source**: parties.schema.json

In MCDS an [organisation](https://infocaps.mortarcaps.org/definitions/organisation) is also conceptually a [party](https://infocaps.mortarcaps.org/definitions/party). Associating a ROR to an organisation is slightly different to associating a partyID, as the array `@.organisationUniqueIDs[]` should contain the associated ROR within an [organisationUniqueID](#organisationuniqueid) object.

**Implementation Advice**:
- Institutional systems and workflows should be able to record a ROR as a primary persistent identifier for any organisation. RORs allow the identification of collaborations with external institutions and individuals, and aid in the tracking of organisations over time, regardless of name changes, parent and subsidiary relationships, and changing internal structures.
- For systems and workflows that create PIDs, update PIDs, or provide information across institutional boundaries, the administering institution must be able to apply their own ROR to the released metadata (MCDS format or otherwise). This can ensure each institution's research is appropriately acknowledged, across programs and policies, in collaboration and reporting, through citation, and in future research and innovation.
- A ROR can be obtained by any organisation that produces, funds, facilitates, manages, publishes, or is involved in scholarly research. Additional guidance can be found at the following reference: [ROR Scope and Criteria for Inclusion](https://ror.org/registry/#scope-and-criteria-for-inclusion).

**Related Requirements**:
- "All Administering Organisations applying for an ARC grant have a Research Organisation Registry (ROR) identifier." -- [ARC's Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)
- "Require that Administering Institutions provide a ROR" -- [NHMRC Persistent Identifiers Action Plan](https://www.nhmrc.gov.au/research-policy/research-quality/nhmrc-persistent-identifiers-action-plan)

### **researchApplication**
**Source**: researchadmin.schema.json

A [researchApplication](https://infocaps.mortarcaps.org/definitions/researchApplication) does not have an associated priority PID at this point. However, the following associated objects should have PIDs:
- the `@.chiefInvestigatorPartyID` property and `@.investigatorPartyIDs[]` array property should link to all investigators and listed recipients -- [staff](#party-person-student-graduate-staff), [student](#party-person-student-graduate-staff), or [person](#party-person-student-graduate-staff) objects -- which must capture the recipient's **ORCID**.
- the `@.administeringOrganisationID` property should link to an [organisation](#organisation) object which must capture the administering organisation's **ROR**.
- Consider capturing a **RAiD** that identifies a specific project applying for an award. In this case, the `@.relatedEntities[]` property should include a reference to a [researchProject](#researchproject) that captures the **RAiD**.

**Implementation Advice**:
- For research awards, it is crucial that information management systems and workflows capture the ORCIDs of all investigators. ORCIDs ensure collaborations with external individuals and institutions can be tracked across all applications, awards, and projects and ORCIDs prevent duplicate data in information management systems.

**Related Requirements**:
- "The ARC will request named personnel supply their ORCID when applying for ARC grants." -- [ARC's Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)


### **researchAward**
**Source**: researchadmin.schema.json

A [researchAward](https://infocaps.mortarcaps.org/definitions/researchAward) can be an award of funds or a grant by external organisations ("funders"), or targeted co-investment by an external organisation, or an internal award of funds, or an allocation of any resource based on a competitive process (e.g. time, expert support, or infrastructure access). The following are the PID requirements:
- the `@.researchAwardUniqueIDs[]` array property must contain the associated award or grant **DOI** as a [researchIdentifier](#researchidentifier) object. DataCite and Crossref provide award DOI types. (ref. [DataCite awards](https://support.datacite.org/docs/registering-datacite-dois-for-awards), [Crossref grants](https://www.crossref.org/documentation/research-nexus/grants/))
- the `@.recipientPartyIDs[]` array property should link to all investigator or listed recipients -- [staff](#party-person-student-graduate-staff), [student](#party-person-student-graduate-staff), or [person](#party-person-student-graduate-staff) objects -- which must capture the recipient's **ORCID**.
- the `@.recipientOrganisationID` property should link to an [organisation](#organisation) object which must capture the recipient organisation's **ROR**.
- the various awarding and recipient organisations, via the `@.fundingContributions[].fromPartyID` and `@.fundingContributions[].toPartyID` properties, should link to an [organisation](#organisation) object which should capture the organisation's **ROR**.
- Consider capturing a **RAiD** that identifies a specific project associated with the award. In this case, the `@.relatedEntities[]` property should include a reference to a [researchProject](#researchproject) that captures the **RAiD**.

**Implementation Advice**:
- Institutional systems and workflows should be able to record a DOI as a primary persistent identifier for awards. DOIs can then be used to verify local information against funder updated records, if necessary.
- For research awards in general, it is crucial to capture the lead organisation and collaborating organisations, which can be identified by RORs.
- For research awards in general, it is crucial to capture the list of investigators and recipients by their associated ORCIDs, particularly important for tracking external collaborators. An ORCID ensures that ongoing collaborations with external individuals can be tracked and prevents duplicate data in information management systems.
- For research awards in general, it is recommended that they link to research objects such as projects, outputs, and resources (e.g. access to facilities and instruments). This MCDS guide recommends projects and resources linking to awards as the primary links, with outputs linking to awards via the project.
- For more information see the [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351), section "Recipe - Grants Management".

**Related Requirements**:
- "for all newly awarded NHMRC grants, CIAs must have a valid ORCID recorded in their Sapphire profile to be eligible to hold NHMRC-funded grants" -- [NHMRC and MRFF Open Science Policy](https://www.nhmrc.gov.au/about-us/resources/nhmrc-and-mrff-open-science-policy)
- "The ARC will require ORCIDs to be supplied for named personnel on successful NCGPs grants that open after 1 July 2026" -- [ARC's Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)
- "All research outputs must be listed in the project Final Report and must have a DOI." -- page 3, [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)
- "Metadata for all research outputs arising from ARC funded research must be openly accessible in an institutional repository... Metadata must include: Author(s) and their ORCIDs; ... ARC Grant DOI; ARC ROR https://ror.org/05mmh0f86 ; DOI for the research output; ..." -- page 4, [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)
- "For grant opportunities that require submission of a final report, research outputs from the grant must be identified in that final report. Appropriate persistent identifiers, such as a DOI, must be provided for each listed research output." -- section "1.3 Reporting", [NHMRC and MRFF Open Science Policy](https://www.nhmrc.gov.au/about-us/resources/nhmrc-and-mrff-open-science-policy)


### **researchProject**
**Source**: researchadmin.schema.json

A [researchProject](https://infocaps.mortarcaps.org/definitions/researchProject) can represent any research project or unambiguously identifiable research activity. The following are the PID requirements:
- the array `@.projectUniqueIDs[]` may contain the **RAiD** that identifies the project as an [entityUniqueID](#entityuniqueid) object.
- the `@.projectLeadPartyID` property and `@.participantPartyIDs[]` array property should link to all project contributors -- [staff](#party-person-student-graduate-staff), [student](#party-person-student-graduate-staff), or [person](#party-person-student-graduate-staff) objects -- which must capture the contributor's **ORCID**.
- the `@.participantPartyIDs[]` array property can also link to all collaborating [organisation](#organisation) objects, especially if collaborating individuals are unknown. These objects must capture the organisation's **ROR**. (In MCDS an orgnisationID is a valid partyID, so this can be supported by the array property.)
- the `@.administeringOrganisationID` should link to an [organisation](#organisation) object which must capture the administering organisation's **ROR**.
- the `@.awardID` property should link to all [researchAward](#researchaward) objects which should capture the award's **DOI**.

**Implementation Advice**:
- Institutional systems and workflows should be able to record a RAiD as the primary persistent identifier for research projects.
- Institutional systems and workflows should be able to read RAiD metadata to populate research project information or to identify project information updates.
- Institutional systems and workflows should be able to mint and update a RAiD for a research project. An institution should not assume it is the sole authority for a project RAiD, so systems should read a RAiD's metadata record for potential updates prior to making any updates. Systems should also support checking for an existing RAiD prior to minting a new RAiD.
- For research projects in general, it is crucial to capture the the lead organisation and collaborating organisations, that can be identified by a ROR.
- For research projects in general, it is crucial to capture the list of contributors by their associated ORCIDs, particularly important for tracking external collaborators. An ORCID ensures that ongoing collaborations with external individuals can be tracked and prevents duplicate data in information management systems.
- For research projects in general, it is recommended that they link to research objects such as awards, outputs, and resources (e.g. access to facilities and instruments). This MCDS guide recommends projects link to awards as the primary links, with outputs and resources linking back to the project.
- For projects associated with multiple institutions, it is recommended that the lead/administering institution be able to create a RAiD populated with associated information system metadata and links.
- For administering organisations and researchers, RAiDs can be used to disseminate up-to-date information about the project to collaborators and stakeholders, but this will be most effective if PIDs are captured for each link/association. RAiDs can also be used by collaborators to verify their local information records against updates from across the project. In the longer term, as collaborators continue to associate outputs and subsequent activities to a RAiD, RAiD metadata serves as a history and map of a project's outcomes, that can be used to evaluate a project's impact. For more information see the [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351), section "Recipe - Project and Activity Tracking, and RAiD".

**Related Requirements**:
- "ARC will encourage Administering Organisations to mint a RAiD for ARC funded projects and will request that, if they are available, they be provided to the ARC. ... The use of RAiDs for NCGP projects will increase the ARC’s ability to track funding and projects across institutions and map the impact of funding over time." -- [ARC's Persistent Identifier (PID) Action Plan](https://doi.org/10.83116/6qa6-r573)


### **researchOutput**
**Source**: researchadmin.schema.json

A [researchOutput](https://infocaps.mortarcaps.org/definitions/researchOutput) can represent all forms of research output, including: traditional research outputs such as journal articles, dissertations, conference papers and reports; creative works such as audio or visual art, exhibitions, and physical objects; and all other non-traditional research outputs, for example datasets, software, standards, protocols and preregistrations. (ref. [DataCite resource types](https://support.datacite.org/docs/what-are-the-resource-types-for-datacite-dois), [Crossref resource types](https://www.crossref.org/documentation/research-nexus/#what-types-of-resources-and-records-can-be-registered-with-crossref)) The following are the PID requirements:
- the array `@.researchUniqueIDs[]` should contain the **DOI** that identifies the research output as a [researchIdentifier](#researchidentifier) object.
- the `@.publisher` property should link to the associated [organisation](#organisation) object which should capture the publisher's **ROR**.
- the `@.projectID` property should link to the associated [researchProject](#researchproject) object which may capture the project **RAiD**.
- the `@.contributors[].contributorID` within the `@.contributors[]` array property should link to all output contributors -- [staff](#party-person-student-graduate-staff), [student](#party-person-student-graduate-staff), [graduate](#party-person-student-graduate-staff), or [person](#party-person-student-graduate-staff) objects -- which must capture the contributor's **ORCID**.
- the contributor's role is stored in `@.contributors[].contributorRole.code`. It is recommended that this come from the DOI schema types, which should be indicated by setting the value of `@.contributors[].contributorRole.organisationName` to either `"DataCite"` or `"Crossref"`. (ref. [DataCite contributor types](https://datacite-metadata-schema.readthedocs.io/en/4.7/appendices/appendix-1/contributorType/), [Crossref contributor roles](https://www.crossref.org/documentation/schema-library/markup-guide-metadata-segments/contributors/#00011))
- the type of output is stored in `@.researchOutputType.code`. It is recommended that this come from the DOI schema types, which should be indicated by setting the value of `@.researchOutputType.organisationName` to either `"DataCite"` or `"Crossref"`. (ref. [DataCite schema resource types](https://datacite-metadata-schema.readthedocs.io/en/4.7/appendices/appendix-1/resourceTypeGeneral/), [Crossref types query](https://api.crossref.org/types))

**Implementation Advice**:
- Institutional systems and workflows should expect to record a DOI as the primary persistent identifier for the full range of research output types, including: publications, grey literature, reports, discussion papers, creative works, datasets, and other research artefacts.
- For research outputs in general, it is crucial to capture the publisher, venue, or outlet, as this is often one factor in assessing its significance.
- For research outputs in general, it is crucial to capture the list of contributors and their associated ORCIDs, as this can be used to recognise internal collaborators, and collaborations with external organisations.
- For research outputs in general, it is recommended that they link to the full range of other research objects, such as projects, awards, resources (e.g. access to facilities and instruments). This MCDS guide recommends linking to outputs via projects as the primary link, with awards and resources linking to outputs via the project.
- To greatly reduce the need for administrative data entry and record linking, capture a DOI first, then use the DOI metadata to automatically populate local data and record links. This is not only faster but can reduce data entry errors.
- To reduce researcher workload in research output collection processes, a researcher's ORCID profile can be used to harvest new research outputs for each researcher. (ref. [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351), section "Recipe - Researcher Profiles and ORCID")

**Related Requirements**:
- "All research outputs must be listed in the project Final Report and must have a DOI." -- page 3, [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)
- "For grant opportunities that require submission of a final report, research outputs from the grant must be identified in that final report. Appropriate persistent identifiers, such as a DOI, must be provided for each listed research output." -- section "1.3 Reporting", [NHMRC and MRFF Open Science Policy](https://www.nhmrc.gov.au/about-us/resources/nhmrc-and-mrff-open-science-policy)
- "Metadata for all research outputs arising from ARC funded research must be openly accessible in an institutional repository... Metadata must include: Author(s) and their ORCIDs; ... ARC Grant DOI; ARC ROR https://ror.org/05mmh0f86 ; DOI for the research output; ..." -- page 4, [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)
- "All research outputs from ARC funded research must clearly acknowledge the ARC and include the grant identification number, the grant DOI and the ARC’s ROR(https://ror.org/05mmh0f86)." -- page 7, [ARC Open Access Policy, version: 2026.1](https://doi.org/10.83116/wx45-pr70)


### **researchResource**
**Source**: researchadmin.schema.json

A [researchResource](https://infocaps.mortarcaps.org/definitions/researchResource) can represent the **association of any resource** to an owner, project, or award, that is used to deliver research, including facilities, services and instruments. The following are the PID requirements:
- the array `@.researchResourceUniqueIDs[]` should contain the **DOI** that uniquely identifies the resource, encoded as a [researchIdentifier](#researchidentifier) object.
- the `@.allocatedToProjectID` property should link to the associated [researchProject](#researchproject) object which should capture the project **RAiD**.
- the `@.allocatedToAwardID` property should link to the associated [researchAward](#researchaward) object which should capture the award **DOI**.
- The administering organisation of the resource should be captured by an identifying **ROR**, and this may be obtained directly from the resource **DOI**.

**Implementation Advice**:
- Institutional systems and workflows should be able to record a DOI as the primary persistent identifier for a research instrument or research service.
- For research resource allocations in general, it is recommended that they link to research objects such as awards and projects.
- For organisations administering the resource (institutions or facilities), if the resource can be used by external collaborators or if it is desirable to track utilisation in broader research activities (via RAiDs), then the organisation should mint a DataCite DOI with the `resourceTypeGeneral` attribute set to `Instrument` or `Service`. Instruments should follow the [PIDInst metadata schema](https://docs.pidinst.org/en/latest/datacite-cookbook/index.html). Additional guidance can also be found in the following references: [Best Practices: PIDs for Instruments](https://doi.org/10.5281/zenodo.7759200), [Australasian Best Practices: Identifiers for Research Organisations and Facilities](https://doi.org/10.5281/zenodo.19658762), [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351) (section "Recipe - Infrastructure, Facilities, Platforms and Instruments").


### **researchData**
**Source**: researchadmin.schema.json

A [researchData](https://infocaps.mortarcaps.org/definitions/researchData) record does not have an associated priority PID at this point. However, the following associated objects should have PIDs:
- the `@.projectID` property should link to an associated [researchProject](#researchproject) object which may capture the project **RAiD**.
- the `@.relatedEntities[]` array property should link to any research outputs that the data underpins by including references to [researchOutput](#researchoutput) objects which should have captured **DOIs**.


### **researchOutcome**
**Source**: researchadmin.schema.json

A [researchOutcome](https://infocaps.mortarcaps.org/definitions/researchOutcome) record does not have an associated priority PID at this point. However, the following associated objects should have PIDs:
- the `@.projectID` property must link to the associated [researchProject](#researchproject) object which may capture the project **RAiD**.
- the `@.outputIDs[]` array property should contain any **DOIs** that identify the evidentiary outputs as [researchIdentifier](#researchidentifier) objects.


### **researchImpact**
**Source**: researchadmin.schema.json

A [researchImpact](https://infocaps.mortarcaps.org/definitions/researchImpact) record does not have an associated priority PID at this point. However, the following associated objects should have PIDs:
- the `@.projectID` property must link to the associated [researchProject](#researchproject) object which may capture the project **RAiD**.



## Examples

One sample file included in the MCDS v2.1.1 package demonstrates PID values, providing useful reference points for how the standard currently represents Australia's national priority PIDs. (source: `MCDSv2.1.1/samples/research-sample.json`) It covers four of the five priority PIDs across persons, organisations, projects, awards, and outputs.


### A Clarification on Scoped Property Definitions

RORs can be, and have been, used in several MCDS examples to define or scope the format of a property (e.g. text form, schema, vocabulary, local-identifier), and this indicates which organisation maintains that definition and scope. And in related examples, the organisation identified is DataCite or Crossref, as the property includes the use of DataCite or Crossref defined metadata types. To clarify, it is not intended that these identify an object's association with a ROR or DOI, they are merely used to identify the format and definition of an object's property. The MCDS format examples in question all use the following properties: `@.identifier.organisationID` or `@.identifier.entityID` or `@.identifier.organisationUniqueID`.

Using a ROR to identify the standard definition or format of a property, as being maintained by an administering organisation, is not a requirement of the National PID Strategy.


### **ORCID**

The following is an exemplar ORCID encoded as an [entityUniqueID](https://infocaps.mortarcaps.org/definitions/entityUniqueID):
```json
{
  "organisationUniqueID": {
    "organisationUniqueIDType": "Global Research Registry",
    "organisationID": "ORCID"
  },
  "entityID": "https://orcid.org/0000-0002-3639-2080",
  "systemID": "ORCID",
  "isExternalID": true,
  "status": { "en": "Active" }
}
```


### **ROR**

The following is a typical ROR encoded as an [organisationUniqueID](https://infocaps.mortarcaps.org/definitions/organisationUniqueID), in this case the ROR represents a University:
```json
{          
  "organisationUniqueIDType": "ROR",
  "organisationID": "https://ror.org/02bfwt286"
}
```


### **DOI**

The following is an exemplar output DOI encoded as a [researchIdentifier](#researchidentifier), and in this case the DOI represents a research output (Crossref type `journal-article`):
```json
{
  "researchIdentifierType": {
    "jurisdiction": "International",
    "organisationName": "DataCite",
    "systemName": "DataCite Metadata Properties",
    "publishedDate": "2026-03-03",
    "topic": "research identifier types",
    "code": "DOI"
  },
  "identifier": {
    "organisationUniqueID": {
      "organisationUniqueIDType": "Global Research Registry",
      "organisationID": "https://www.crossref.org"
    },
    "systemID": "DOI",
    "entityID": "https://doi.org/10.1088/1748-0221/3/08/S08003",
    "isExternalID": true
  }
}
```
Note that in MCDS the value `@.researchIdentifierType.organisationName="DataCite"` may appear contraditory, but this only indicates that the type is a DOI (not a DataCite DOI). The `@.identifer` is an [entityUniqueID](#entityuniqueid) object, so the `@.identifier.organisationUniqueID.organisationID` indicates the specific type of DOI, with a value of either `"https://www.crossref.org"` or `"https://datacite.org"`.

The following is a typical DataCite DOI encoded as a [researchIdentifier](#researchidentifier), and in this case the DOI represents a research award (DataCite resourceTypeGeneral `Award`):
```json
{
  "researchIdentifierType": {
    "jurisdiction": "International",
    "organisationName": "DataCite",
    "systemName": "DataCite Metadata Properties",
    "publishedDate": "2026-03-03",
    "topic": "research identifier types",
    "code": "DOI"
  },
  "identifier": {
    "organisationUniqueID": {
      "organisationUniqueIDType": "Global Research Registry",
      "organisationID": "https://datacite.org"
    },
    "entityID": "https://doi.org/10.3565/8d3z-sq52",
    "systemID": "DOI",
    "isExternalID": true
  }
}
```


### **RAiD**

The following is an exemplar RAiD encoded as an [entityUniqueID](https://infocaps.mortarcaps.org/definitions/entityUniqueID):
```json
{
  "organisationUniqueID": {
    "organisationUniqueIDType": "Global Research Registry",
    "organisationID": "RAiD"
  },
  "entityID": "https://raid.org/10.71826/e2a29a82",
  "systemID": "RAiD",
  "isExternalID": true
}
```



## Appendix

The following are useful PID references taken from discussions during development of the MCDS research administration schema.

Schemas for each of the 5 priority PIDs are provided by international organisations:
- [ORCID](https://info.orcid.org/documentation/integration-guide/orcid-record/)
- [RAiD](https://metadata.raid.org/en/v1.6/core/core.html)
- [ROR](https://ror.readme.io/docs/ror-data-structure)
- DOI references
  - [DataCite DOIs](https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/)
  - [Crossref DOIs](https://www.crossref.org/documentation/schema-library/required-recommended-elements/) (for publisher produced publications)
  - [PIDINST schema mappings onto DataCite DOIs](https://docs.pidinst.org/en/latest/datacite-cookbook/metadata.html#mapping-of-pidinst-metadata-onto-datacite) (for instruments)
- [IGSN schema mappings onto DataCite DOIs](https://support.datacite.org/docs/igsn-id-metadata-recommendations) (for samples)

Example identifiers for reference:
- An ORCID 0000-0002-3049-1221 or more explicitly https://orcid.org/0000-0002-3049-1221
- A Crossref DOI 10.1088/1748-0221/3/08/S08003 or https://doi.org/10.1088/1748-0221/3/08/S08003
- A DataCite DOI https://doi.org/10.26188/12452864
- A RAiD https://raid.org/10.71826/e2a29a82
- An IGSN https://doi.org/10.60510/icdp5054ehw1001 which can also be represented as igsn:10.60510/icdp5054ehw1001
- A ROR https://ror.org/01ej9dk98

DOI.org is the top-level authority, providing top-level governance and federation services to a number of registration agencies (e.g. DataCite DOI, Crossref DOI), leveraged by several identifier systems (e.g. IGSN, RAiD). DataCite is a Registration Agency which provides infrastructure (e.g. metadata for the DOI https://doi.org/10.26188/12452864 can be obtained from the DataCite system via this URL https://api.datacite.org/dois/10.26188/12452864 ). When an organisation creates a DOI, it is often called "minting", and the organisation is often considered the custodian of the DOIs they mint. For DOIs, initially at least, their prefix (e.g. "10.26188") indicates one of a small number of "repositories" that the organisation has custody of. However, any DOI can be transferred into the custody of any other repository, organisation, and/or registration agency, so the prefix "10.26188" on a DOI is ultimately meaningless, but helps assure uniqueness during initial minting. (An API call to read DOI metadata from a DataCite system returns information about the client repository and provider organisation. e.g. `{"client":{"data":{"id":"**unimelb.repo1**","type":"clients"}},"provider":{"data":{"id":"**unimelb**","type":"providers"}}}` )

[ORCID.org](https://orcid.org) and [ROR.org](https://ror.org) are not related the top-level DOI authority or registration agencies. They both operate as individual and centralised global registries (each acting as the international registration authority and agency).
