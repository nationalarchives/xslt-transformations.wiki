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

## InformationAsset within BIA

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


## Result XML

```XML
<BIA xmlns:fcd="http://xip-bia/functions/coverage-date"
     xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
   <InformationAsset>
      <IAID>883dc485-4e20-46e0-b79a-57779e7957e0</IAID>
      <SourceLevelId>6</SourceLevelId>
   </InformationAsset>
</BIA>
```