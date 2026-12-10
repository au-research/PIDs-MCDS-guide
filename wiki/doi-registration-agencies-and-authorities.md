---
type: concept
title: DOI Registration Agencies and Authorities
description: How DOI.org, DataCite and Crossref relate, what minting and custody mean, and how ORCID and ROR operate as independent registries, from the MCDS guide appendix.
tags: [doi, datacite, crossref, registration-agency, minting, orcid, ror, governance]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-12-10T18:00:00+11:00
aliases: [DOI authority, DataCite, Crossref, Registration agencies]
---
# DOI Registration Agencies and Authorities

**Summary**: DOI.org is the top-level authority over registration agencies such as DataCite and Crossref, and several other identifier systems build on it. ORCID and ROR are separate, centralised global registries (source: Guide for MCDS and the Australian PID Strategy.md, Appendix).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

## Structure of the DOI system

- DOI.org provides top-level governance and federation services to registration agencies (for example DataCite and Crossref). Several identifier systems, such as [IGSN](igsn.md) and [RAiD](raid.md), leverage this structure (source: Guide for MCDS and the Australian PID Strategy.md).
- DataCite is a registration agency that provides infrastructure. For example, metadata for a DataCite DOI can be read through the DataCite API at `https://api.datacite.org/dois/{doi}`. Crossref covers publisher-produced publications (source: Guide for MCDS and the Australian PID Strategy.md).
- IGSN and RAiD are separate identifiers from DOIs, but both leverage the DataCite infrastructure (clarification provided by the user during ingest; the guide's appendix lists IGSN metadata as mapped onto DataCite DOIs).
- Creating a DOI is often called "minting", and the minting organisation is often treated as the custodian of its DOIs.
- A DOI prefix (such as "10.26188") initially indicates one of a small number of repositories the organisation holds. Any DOI can later be transferred to another repository, organisation or registration agency, so the prefix should not be used to determine relationships, although it helps assure uniqueness at minting.
- A DataCite API call returns information about the client repository and provider organisation, for example `{"client":{"data":{"id":"unimelb.repo1","type":"clients"}},"provider":{"data":{"id":"unimelb","type":"providers"}}}`.

(Bullets 4 to 6: source: Guide for MCDS and the Australian PID Strategy.md, Appendix.)

## ORCID and ROR

[ORCID](orcid.md) and [ROR](ror.md) are not related to the top-level DOI authority or its registration agencies. Each operates as an individual, centralised global registry and acts as its own international registration authority and agency (source: Guide for MCDS and the Australian PID Strategy.md).

## How this shows up in MCDS

In [MCDS](mcds-mortarcaps-higher-learning-data-standard.md), `@.identifier.organisationUniqueID.organisationID` records which kind of DOI it is: `"https://www.crossref.org"` or `"https://datacite.org"`. `@.researchIdentifierType.organisationName` set to `"DataCite"` only indicates the type is a DOI, not a DataCite DOI. See [MCDS PID Schema Objects](mcds-pid-schema-objects.md).

Where MCDS examples use a ROR, DataCite or Crossref value to scope a property's format or definition, they show which organisation maintains it. They do not identify an association with a ROR or DOI, and the National PID Strategy does not require them (source: Guide for MCDS and the Australian PID Strategy.md).

## Schema references for the five priority PIDs

The guide's appendix lists the schemas published by the international organisations: ORCID record structure, RAiD core metadata (v1.6), ROR data structure, DataCite DOI properties, Crossref required and recommended elements, PIDINST mappings onto DataCite DOIs (for instruments), and IGSN mappings onto DataCite DOIs (for samples). See the [guide](guide-for-mcds-and-the-australian-pid-strategy.md) for the links.

## Related pages

- [DOI](doi.md)
- [IGSN](igsn.md)
- [RAiD](raid.md)
- [ORCID](orcid.md)
- [ROR](ror.md)
- [MCDS PID Schema Objects](mcds-pid-schema-objects.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [DataCite DOI metadata API example](https://api.datacite.org/dois/10.26188/12452864) (cited by the guide)
- [3] [DataCite metadata schema properties](https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/) (cited by the guide)
