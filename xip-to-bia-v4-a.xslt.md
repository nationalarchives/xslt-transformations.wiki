# xip-to-bia-v4-a.xslt

This document covers the `xip-to-bia-v4-a.xslt`, how it works
from a high level as well as more detailed information.

This is a document is currently a **WORK IN PROGRESS**.

## High Level View

* This XSLT converts XIP documents into BIA documents
* The BIA Format is a custom TNA XML format, defined by TNA / Discovery. 

## Medium Level View

This XSLT includes 5 other XSLTs, directly or transitively

| XSLT                                             | Lines of code (2nd Dec 2022)  |
|--------------------------------------------------|-------------------------------|
| xip-to-bia-v4-a.xslt                             | 520                      |
| xip-to-bia-v4-b.xslt                             | 213                      |
| xip-to-bia-v4-templates.xslt                     | 656                      |
| xip-to-bia-v4-functions.xslt                     | 660                      |
| xip-to-bia-v4-transcription-scope-template.xslt  | 299                      |
| xip-to-bia-coverage-date-functions.xslt          | 297                      |
| **TOTAL**                                        | **2,645**                     |

## Transform Info

| Name            | Value                          |
|-----------------|--------------------------------|
| Type            | Document-To-Document Transform |
| Input Document  | XIP Document                   |
| Result Document | BIA Document                   |
| Parameters      | 3 Required Parameters          |

## Mappings

The XSLT will produce a BIA Document (root node `BIA`).

* `DeliverableUnit` elements map to `InformationAsset` elements and optionally also produce `AccessRegulation` elements.
* `Manifestation` elements map to `Replica` elements, providing there are digital files.

| From (XIP)      | Maps To (BIA)    |
|-----------------|------------------|
| DeliverableUnit | InformationAsset |
| DeliverableUnit | AccessRegulation |
| Manifestation   | Replica          |

## InformationAsset and how it is built

An `InformationAsset` element is created largely from a `DeliverableUnit`.

Exactly how the `InformationAsset` is produced and the logic chosen
on how to build it differs, depending on the presence of elements.

* **If** the `DeliverableUnit` element contains a `tnaxm:metadata` element, the `InformationAsset` element will be built largely from `xip-to-bia-v4-b.xslt`
* **Else If** the `DeliverableUnit` element contains a `tna:metadata` element, the `InformationAsset` element will be built largely from `xip-to-bia-v4-a.xslt`

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">
  <DeliverableUnit>
    ...
      <Metadata>
        
        <!-- If following exists, Use instructions from xip-to-bia-v4-b.xslt -->
        <tnaxm:metadata xmlns:tnaxm="http://nationalarchives.gov.uk/metadata/" />
        
        <!-- ELSE IF the following element exists, Use instructions from xip-to-bia-v4-a.xslt -->
        <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#" />
      </Metadata>
    ...
  </DeliverableUnit>
</XIP>
```

## InformationAsset, when built by xip-to-bia-v4-a.xslt

### IAID Element (via xip-to-bia-v4-a.xslt)

The `IAID` element's value is taken from the `tna:iaid` RDF/XML field 
located within the Cataloguing Metadata (providing it is there)
at the XPath Location:

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:iaid
```

Otherwise, if there is nothing there, then the `IAID` Element's value
is taken directly from the `DeliverableUnitRef` element of the `DeliverableUnit`
we are currently processing.

_NOTE: Code which produces this found in xip-to-bia-v4-a.xslt_

### SourceLevelId Element  (via xip-to-bia-v4-a.xslt)

The `SourceLevelId` element's value will be either 3, 6, 7 or empty.

Within the Metadata / `tna:Cataloguing` element, the XSLT looks for the
presence of an RDF/XML element, one of `tna:itemIdentifier`, 
`tna:pieceIdentifier` or `tna:seriesIdentifier`.

If it finds none of these elements present, then it produce an
empty `<SourceLevelId />` element.  

| Mapping Condition              | SourceLevelId |
|--------------------------------|---------------|
| if tna:itemIdentifier exists   | 7             |
| if tna:pieceIdentifier exists  | 6             |
| if tna:seriesIdentifier exists | 3             |
| Fallback / Defaults to         | empty value   |

## Sample XML

```XML
<InformationAsset>
  <IAID>883dc485-4e20-46e0-b79a-57779e7957e0</IAID>
  <SourceLevelId>6</SourceLevelId>

  <ParentIAID>71937a58-8f72-47f4-a6e2-35b7b31c0b8c</ParentIAID>
  <Reference>FCO 37/TQM/Z</Reference>
  <CatalogueId>0</CatalogueId>
  <LegalStatus>Public Record(s)</LegalStatus>
  <Title>FS</Title>
  <CoveringDates>2021 Dec 15</CoveringDates>
  <PhysicalDescriptionExtent>1</PhysicalDescriptionExtent>
  <PhysicalDescriptionForm>digital record</PhysicalDescriptionForm>
  <HeldBy>
    <HeldBy>
      <Corporate_Body_Name_Text>The National Archives, Kew</Corporate_Body_Name_Text>
    </HeldBy>
  </HeldBy>
  <ClosureType>A</ClosureType>
  <ClosureCode>0</ClosureCode>
  <RecordOpeningDate>20221205</RecordOpeningDate>
  <ClosureStatus>O</ClosureStatus>
  <ScopeContent>
    <Description/>
  </ScopeContent>
  <Arrangement>This born digital record was arranged under the following file structure: </Arrangement>
  <BatchId>FCO37Y21HB002</BatchId>
  <CoveringFromDate>20211215</CoveringFromDate>
  <CoveringToDate>20211215</CoveringToDate>
  <LiveFlag>0</LiveFlag>
  <Digitized>true</Digitized>
</InformationAsset>
```

## InformationAsset, when built by xip-to-bia-v4-b.xslt

