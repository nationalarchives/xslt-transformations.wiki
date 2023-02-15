# bia_add_fields_for_redacted.xslt

This document covers the `bia_add_fields_for_redacted.xslt`,
how it works  from a high level as well as more detailed information.

## High Level View

* This XSLT adds or enhances existing BIA documents
* Specifically the XSLT Adds or Updates `RelatedMaterials` content inside each `InformationAsset` block

## Transform Info

| Name            | Value                |
|-----------------|----------------------|
| Type            | Identity Transform   | 
| Input Document  | BIA Document         |
| Result Document | BIA Document         |
| Parameters      | 1 Required Parameter |

### Parameters

| Name                 | Description                        | MANDATORY |
|----------------------|------------------------------------|-----------|
| parent-id            | Parent ID, which is perhaps a UUID | YES       |

**IMPORTANT:** Despite the `parent-id` being **defined** as a required
parameter, it is never
actually used anywhere within this XSLT directly and could
be set to optional or removed.

## InformationAsset block updates

Every `InformationAsset` block will have a new
or `RelatedMaterials` updated element.

## The logic used when updating/adding to RelatedMaterials

The XSLT looks at existing `IAID` and `RelatedMaterials` elements
within each `InformationAsset` block to determine which
scenario to run.

The format of `InformationAsset/IAID` is assumed to be either
a plain [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier),
e.g. "32b2e92c-c935-4e04-94d1-b6f6828ebfa7",
OR a "**Redacted Record**" which is a
[UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)
suffixed by an underscore and a number, i.e.
"32b2e92c-c935-4e04-94d1-b6f6828ebfa7<strong>_1</strong>".

| Condition                                                                                               | Result Update                 |
|---------------------------------------------------------------------------------------------------------|-------------------------------|
| If `IAID` is a "Redacted Record" **AND** `RelatedMaterial` contains some content                        | See [Scenario 1](#scenario-1) |
| If `IAID` is a "Redacted Record" **AND** `RelatedMaterial` contains NO content or doesn't exist         | See [Scenario 2](#scenario-2) |
| If `IAID` is **NOT** a "Redacted Record" **AND** `RelatedMaterial` contains some content                | See [Scenario 3](#scenario-3) |
| If `IAID` is **NOT** a "Redacted Record" **AND** `RelatedMaterial` contains NO content or doesn't exist | See [Scenario 4](#scenario-4) |

### Scenario 1

TODO `Related`
NOTE: This could be reduced down to 2 Scenarios

### Scenario 2

### Scenario 3

### Scenario 4


