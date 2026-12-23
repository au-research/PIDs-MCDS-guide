---
type: priority-pid
title: DOI (Digital Object Identifier)
description: The global standard for identifying and citing research assets, used in MCDS for outputs, awards and resources (instruments and services), wrapped in a researchIdentifier object.
resource: https://www.doi.org
tags: [priority-pid, doi, digital-object-identifier, datacite, crossref, mcds]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-07-23
aliases: [DOI, DOIs, Digital Object Identifier]
---
# DOI (Digital Object Identifier)

**Summary**: A DOI is the global standard for identifying and citing research assets that are produced (outputs) or built upon (inputs), such as creative works, knowledge assets and digital assets (source: Guide for MCDS and the Australian PID Strategy.md). It is one of the five priority PIDs in the Australian National PID Strategy.

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

## Two roles for DOIs

The guide describes DOIs in two groups (source: Guide for MCDS and the Australian PID Strategy.md):

- **Inputs and outputs.** DOIs enable persistent and consistent citation and discovery of assets, as one of the standard measures of future research impact, and retention of and access to assets and integrity records over time.
- **Awards and instruments.** An emerging identifier for other inputs to research, such as awards, funding, necessary instruments and facilities.

DataCite and Crossref both provide award DOI types. Instruments should follow the PIDInst metadata schema, using a DataCite DOI with `resourceTypeGeneral` of `Instrument` or `Service`.

## In MCDS

- Stored as a `researchIdentifier` object (wrapping an `entityUniqueID` with `systemID` "DOI") in `researchAwardUniqueIDs` (awards), `researchUniqueIDs` (outputs) and `researchResourceUniqueIDs` (resources) (source: Guide for MCDS and the Australian PID Strategy.md). As of MCDS v2.1.1, DOIs are always captured this way. See [MCDS PID Schema Objects](mcds-pid-schema-objects.md).
- `@.identifier.organisationUniqueID.organisationID` is `"https://www.crossref.org"` or `"https://datacite.org"`, to show the kind of DOI. `researchIdentifierType` takes values from the international research identifier types reference data.
- researchOutput type and contributor role should preferably use DataCite or Crossref types.
- researchOutcome `outputIDs[]` hold evidentiary output DOIs.

## Funder position

The ARC and NHMRC require DOIs for research outputs listed in final reports, and ARC outputs must include the grant DOI. See [Funder PID Requirements](funder-pid-requirements.md).

## Registration agencies

DOI.org governs registration agencies such as DataCite and Crossref. See [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md).

## Advice for vendors and ARDC service

The ARDC Product Manager for Persistent Identifier Services uses instruments as the worked example for vendors: ask why and how instruments are identified, which schemas the platform must use, and whether the product supports bulk upload, on-the-fly machine-to-machine use or only manual entry (source: 2026-12-22 PID Product Manager interview.txt). Best practice guides for instrument PIDs (version 2.0, from i4iOz) and for facilities are listed in the [interview summary](pid-product-manager-interview-2026-12-22.md) (citations 7 and 8). See [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md).

ARDC's [DataCite DOI Service](https://ardc.edu.au/services/ardc-identifier-services/ardc-datacite-doi-service/) offers a manual web interface and a machine-to-machine API (source: the service page, checked 23 December 2026).

## Related pages

- [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md)
- [Persistent Identifier (PID)](persistent-identifier.md)
- [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md)
- [ORCID](orcid.md)
- [ROR](ror.md)
- [RAiD](raid.md)
- [IGSN](igsn.md)
- [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [Australian National Persistent Identifier (PID) Strategy 2024](https://doi.org/10.5281/zenodo.10656276) (DOI cited as an example only)
- [3] [DataCite metadata schema properties](https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/) (cited by the guide)
- [4] [Crossref required and recommended elements](https://www.crossref.org/documentation/schema-library/required-recommended-elements/) (cited by the guide)
- [5] [PID Product Manager interview (22 December 2026)](pid-product-manager-interview-2026-12-22.md)
- [6] [ARDC DataCite DOI Service](https://ardc.edu.au/services/ardc-identifier-services/ardc-datacite-doi-service/)
- [7] [Best Practices: PIDs for Instruments (Version 2.0)](https://doi.org/10.5281/zenodo.19843233)
