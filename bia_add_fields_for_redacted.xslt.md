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

An `InformationAsset` which has an `IAID` that is a
plain [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)
_has_ "**Related Redacted Records**" if there are other
`InformationAsset`'s elsewhere within the `BIA` document 
which are "**Redacted Records**" sharing the same UUID.

For instance, if This `InformationAsset`'s `IAID` 
value is "32b2e92c-c935-4e04-94d1-b6f6828ebfa7", but there is
another `InformationAsset` within this BIA document with an `IAID`
value of "32b2e92c-c935-4e04-94d1-b6f6828ebfa7<strong>_1</strong>"
then this `InformationAsset` _has_ "**Related Redacted Records**".

| Condition                                                                                                                                                                   | Result Update                 |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| If `IAID` is a "Redacted Record" **AND**`RelatedMaterials` contains some content                                                                                            | See [Scenario 1](#scenario-1) |
| If `IAID` is a "Redacted Record" **AND** `RelatedMaterials` contains NO content or doesn't exist                                                                            | See [Scenario 2](#scenario-2) |
| If `IAID` is **NOT** a "Redacted Record"<br/>**AND** this `InformationAsset` has "Related Redacted Records"<br/>**AND** `RelatedMaterials` contains some content            | See [Scenario 3](#scenario-3) |
| If `IAID` is **NOT** a "Redacted Record"<br/>**AND** this `InformationAsset` has "Related Redacted Records"<br/>**AND** `RelatedMaterials` contains NO content or doesn't exist | See [Scenario 4](#scenario-4) |

### Scenario 1

A `RelatedMaterials` element already exists within the `InformationAsset` we are processing.

* The XSLT **adds** an additional `RelatedMaterial` element within the existing `RelatedMaterials` block
* The additional `RelatedMaterial` element has a `Description` and an `IAID` element
* See [Scenario 1 Logic](#scenario-1-logic) for details on how the new `RelatedMaterial` element is created  

```XML
<InformationAsset>

  <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7_1</IAID>
  <ClosureType>F</ClosureType>

  <RelatedMaterials>
    
    <!-- Existing RelatedMaterial -->
    <RelatedMaterial>
      <Description>Existing content, perhaps taken from a tna:relatedMaterial or dc:relation in a XIP document.</Description>
    </RelatedMaterial>

    <!-- NEW, Added RelatedMaterial -->
    <RelatedMaterial>
      <Description>This is a redacted record. The full record is retained. To make a Freedom of Information request for the full record contact the creating department.</Description>
      <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7</IAID> <!-- Notice: does NOT have _1 suffix -->
    </RelatedMaterial>
  </RelatedMaterials>

</InformationAsset>
```

#### Scenario 1 Logic

##### Description Element

* If the `InformationAsset/ClosureType` has the value "`F`", then the `Description` element will be exactly "This is a redacted record. The full record is retained. To make a Freedom of Information request for the full record contact the creating department."
* Otherwise, the `Description` element will have the value "This is a redacted record. To make a Freedom of Information request for the full record go to"

##### IAID Element

The `IAID` element value will be a plain UUID and is taken from the existing `InformationAsset/IAID`, without any suffix/number, where the Redacted Record information is stripped out.

### Scenario 2

A `RelatedMaterials` element Does Not Exist or has No Content at all, within the `InformationAsset` we are processing.

* The XSLT **adds** a `RelatedMaterials` element into the `InformationAsset`
* It creates one `RelatedMaterial` element child, with a `Description` and an `IAID` element
* See [Scenario 2 Logic](#scenario-2-logic) for details on how the new `RelatedMaterial` element is created

```XML
<InformationAsset>

  <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7_1</IAID>
  <ClosureType>F</ClosureType>

  <RelatedMaterials> <!-- BRAND NEW RelatedMaterials Block -->
    <RelatedMaterial>
      <Description>This is a redacted record. The full record is retained. To make a Freedom of Information request for the full record contact the creating department.</Description>
      <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7</IAID> <!-- Notice: does NOT have _1 suffix -->
    </RelatedMaterial>
  </RelatedMaterials>

</InformationAsset>
```

#### Scenario 2 Logic

##### Description Element

* If the `InformationAsset/ClosureType` has the value "`F`", then the `Description` element will be exactly "This is a redacted record. The full record is retained. To make a Freedom of Information request for the full record contact the creating department."
* Otherwise, the `Description` element will have the value "This is a redacted record. To make a Freedom of Information request for the full record go to"

##### IAID Element

The `IAID` element value will be a plain UUID and is taken from the existing `InformationAsset/IAID`, without any suffix/number, where the Redacted Record information is stripped out.

##### Description Element

* If the `InformationAsset/ClosureType` has the value "`F`", then the `Description` element will be exactly "This is a redacted record. The full record is retained. To make a Freedom of Information request for the full record contact the creating department."
* Otherwise, the `Description` element will have the value "This is a redacted record. To make a Freedom of Information request for the full record go to"

##### IAID Element

The `IAID` element value will be a plain UUID and is taken from the existing `InformationAsset/IAID`, without any suffix/number, where the Redacted Record information is stripped out.

### Scenario 3

The XSLT is processing an `InformationAsset` which is **NOT** a "Redacted Record",
but this `InformationAsset` does have "Related Redacted Records".

A `RelatedMaterials` element already exists
within the `InformationAsset` we are processing.

* The XSLT **adds** additional `RelatedMaterial` element(**s**) within the existing `RelatedMaterials` block
* The additional `RelatedMaterial` element(**s**) have a `Description` and an `IAID` element
* See [Scenario 3 Logic](#scenario-3-logic) for details on how the new `RelatedMaterial` element(**s**) are created

```XML
<InformationAsset>

  <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7</IAID>
  <ClosureType>F</ClosureType>

  <RelatedMaterials>
   
    <!-- Existing RelatedMaterial -->
    <RelatedMaterial>
      <Description>Existing content, perhaps taken from a tna:relatedMaterial or dc:relation in a XIP document.</Description>
    </RelatedMaterial>

    <!-- NEW, Added RelatedMaterial -->
    <RelatedMaterial>
      <Description>To see a closed redacted version of this record go to</Description>
      <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7_1</IAID>
    </RelatedMaterial>

    <!-- NEW, Added RelatedMaterial -->
    <RelatedMaterial>
      <Description>To see an open redacted version of this record go to</Description>
      <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7_2</IAID>
    </RelatedMaterial>
  </RelatedMaterials>

</InformationAsset>
```

#### Scenario 3 Logic

The XSLT iterates through the "Related Redacted Records" associated with
this `InformationAsset`.

Each "Related Redacted Record" is also an `InformationAsset`, in itself.

For each "Related Redacted Record" the XSLT iterates through, it will **add**
an additional `RelatedMaterial` element into the existing `RelatedMaterials`
block.

As we iterate through these "Related Redacted Record", let's call the
current one we are processing `$RelatedInformationAsset`.

##### Description Element

* If `$RelatedInformationAsset/ClosureType` has the value "`F`", then the `Description` element will be exactly "To see a closed redacted version of this record go to"
* Otherwise, the `Description` element will have the value "To see an open redacted version of this record go to"

##### IAID Element

The `IAID` element value is sourced directly from `$RelatedInformationAsset/IAID`.

### Scenario 4

The XSLT is processing an `InformationAsset` which is **NOT** a "Redacted Record",
but this `InformationAsset` does have "Related Redacted Records".

A `RelatedMaterials` element DOES NOT already exist
within the `InformationAsset` we are processing, or contains no content
at all.

* The XSLT **creates** and adds a new `RelatedMaterial` to the `InformationAsset` we are processing.
  * The XSLT also adds `RelatedMaterial` element(**s**) within this `RelatedMaterials` block
* The new `RelatedMaterial` element(**s**) have a `Description` and an `IAID` element
* See [Scenario 4 Logic](#scenario-4-logic) for details on how the `RelatedMaterial` element(**s**) are created

```XML
<InformationAsset>

  <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7</IAID>
  <ClosureType>F</ClosureType>
    
  <!-- NEW, RelatedMaterials block, previously did not exist -->
  <RelatedMaterials>
    <RelatedMaterial>
      <Description>To see a closed redacted version of this record go to</Description>
      <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7_1</IAID>
    </RelatedMaterial>
    <RelatedMaterial>
      <Description>To see an open redacted version of this record go to</Description>
      <IAID>32b2e92c-c935-4e04-94d1-b6f6828ebfa7_2</IAID>
    </RelatedMaterial>
  </RelatedMaterials>

</InformationAsset>
```

#### Scenario 4 Logic

The XSLT iterates through the "Related Redacted Records" associated with
this `InformationAsset`.

Each "Related Redacted Record" is also an `InformationAsset`, in itself.

For each "Related Redacted Record" the XSLT iterates through, it will create
a `RelatedMaterial` element into the `RelatedMaterials` block.

As we iterate through these "Related Redacted Record", let's call the
current one we are processing `$RelatedInformationAsset`.

##### Description Element

* If `$RelatedInformationAsset/ClosureType` has the value "`F`", then the `Description` element will be exactly "To see a closed redacted version of this record go to"
* Otherwise, the `Description` element will have the value "To see an open redacted version of this record go to"

##### IAID Element

The `IAID` element value is sourced directly from `$RelatedInformationAsset/IAID`.

