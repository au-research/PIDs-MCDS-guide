---
type: concept
title: MCDS PID Schema Objects
description: The three MCDS schema objects (entityUniqueID, organisationUniqueID and researchIdentifier) that encode ORCID, RAiD, DOI and ROR identifiers, with the values to set for interoperability.
tags: [mcds, pid, schema, entityUniqueID, organisationUniqueID, researchIdentifier, interoperability]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-12-10T18:00:00+11:00
aliases: [entityUniqueID, organisationUniqueID, researchIdentifier, MCDS PID encoding]
---
# MCDS PID Schema Objects

**Summary**: In [MCDS](mcds-mortarcaps-higher-learning-data-standard.md) a PID is never a bare text string. ORCID, RAiD and DOI are stored as `entityUniqueID` objects (DOIs inside a `researchIdentifier`), and ROR is stored as an `organisationUniqueID` object (source: Guide for MCDS and the Australian PID Strategy.md).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

Objects can have several unique identifiers, so MCDS stores all of them in an array property on the owning object. The array names are listed in [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md) (source: Guide for MCDS and the Australian PID Strategy.md).

## entityUniqueID (common-types.schema.json)

Used for [ORCID](orcid.md), [RAiD](raid.md) and [DOI](doi.md). To ensure interoperability, set these values (source: Guide for MCDS and the Australian PID Strategy.md):

| Property | Value |
| :--- | :--- |
| `@.systemID` | The determining interoperable type. Must be `"ORCID"`, `"RAiD"` or `"DOI"`. |
| `@.entityID` | The identifier string, recommended with the URI prefix `"https://orcid.org/"`, `"https://raid.org/"` or `"https://doi.org/"`. |
| `@.isExternalID` | Should be `true`. |
| `@.organisationUniqueID.organisationID` | `"ORCID"` or `"RAiD"`, or for a DOI either `"https://www.crossref.org"` or `"https://datacite.org"`. |
| `@.organisationUniqueID.organisationUniqueIDType` | Should be `"Global Research Registry"`. |

## organisationUniqueID (common-types.schema.json)

Used for [ROR](ror.md) (source: Guide for MCDS and the Australian PID Strategy.md):

| Property | Value |
| :--- | :--- |
| `@.organisationUniqueIDType` | The determining interoperable type. Must be `"ROR"`. |
| `@.organisationID` | The ROR identifier string, with the prefix `"https://ror.org/"`. |

## researchIdentifier (researchadmin.schema.json)

As of MCDS v2.1.1, a DOI is always captured as an `entityUniqueID` inside a `researchIdentifier` object (source: Guide for MCDS and the Australian PID Strategy.md):

- `@.identifier` holds the encapsulated identifier as an `entityUniqueID` object.
- `@.researchIdentifierType` takes values from the list of international types in `reference/International/research-identifier-types-refdata-v1.0.0.json`.

The guide notes that `@.researchIdentifierType.organisationName` set to `"DataCite"` may look contradictory for a Crossref DOI. It only indicates that the type is a DOI (not specifically a DataCite DOI). The specific kind of DOI is given by `@.identifier.organisationUniqueID.organisationID`, which is either `"https://www.crossref.org"` or `"https://datacite.org"` (source: Guide for MCDS and the Australian PID Strategy.md). See also [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md).

## Examples from the guide

ORCID as an `entityUniqueID`:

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

ROR as an `organisationUniqueID`:

```json
{
  "organisationUniqueIDType": "ROR",
  "organisationID": "https://ror.org/02bfwt286"
}
```

RAiD as an `entityUniqueID`:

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

DOI as a `researchIdentifier` (the guide gives a Crossref `journal-article` example and a DataCite `Award` example, differing in `organisationID` and `entityID`; the Crossref one is shown):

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

(All four examples: source: Guide for MCDS and the Australian PID Strategy.md, section "Examples".)

## Scoped property definitions

Some MCDS examples use a ROR, DataCite or Crossref value in `@.identifier.organisationID`, `@.identifier.entityID` or `@.identifier.organisationUniqueID` to show which organisation maintains the definition or format of a property (for example a text form, schema, vocabulary or local identifier). These values do not identify the object's association with a ROR or DOI. Using a ROR this way is not a requirement of the National PID Strategy (source: Guide for MCDS and the Australian PID Strategy.md).

## Related pages

- [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md)
- [MCDS Rich Linking](mcds-rich-linking.md)
- [MortarCAPS Higher Learning Data Standard (MCDS)](mcds-mortarcaps-higher-learning-data-standard.md)
- [ORCID](orcid.md)
- [ROR](ror.md)
- [DOI](doi.md)
- [RAiD](raid.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [InfoCAPS: entityUniqueID](https://infocaps.mortarcaps.org/definitions/entityUniqueID) (login required)
- [3] [InfoCAPS: organisationUniqueID](https://infocaps.mortarcaps.org/definitions/organisationUniqueID) (login required)
- [4] [InfoCAPS: researchIdentifier](https://infocaps.mortarcaps.org/definitions/researchIdentifier) (login required)
