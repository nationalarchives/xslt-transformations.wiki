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

### Parameters

| Name                 | Description                                     | MANDATORY |
|----------------------|-------------------------------------------------|-----------|
| parent-id            | Parent ID, which is perhaps a UUID              | YES       |
| droid-signature-file | URI/Path to a DROID Signature XML File          | YES       |
| directories          | URI/Path to a Directories XML File              | YES       |
| record-opening-date  | date OR a dateTime, _default: current dateTime_ | NO        | 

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

### SourceLevelId Element (via xip-to-bia-v4-a.xslt)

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

### ParentIAID Element (via xip-to-bia-v4-a.xslt)

The XSLT tries to find a "parent" `DeliverableUnit` within the XIP by
searching for other DeliverableUnit's which have a `DeliverableUnitRef`
which matches the current DeliverableUnit's `ParentRef` field.

If it DOES find a parent `DeliverableUnit`, then the outputted `ParentIAID`
value will is taken from that Deliverable Unit's RDF/XML `tna:iaid` field,
or failing that the original `ParentRef` field reference.

If no parent `DeliverableUnit` is found at all within the source XIP file
then this value will be taken from the Global `parent-id` Parameter which is
passed to the XSLT at runtime.

####  Pseudo code/logic

The logic below may help someone re-writing this perhaps in another
language than XSLT  

```
DeliverableUnit = Current DeliverableUnit We are Processing
ParentDeliverableUnit = Find ANOTHER DeliverableUnit where it's DeliverableUnitRef = our ParentRef

ParentIAID =
  IF ParentDeliverableUnit EXISTS THEN
    IF ParentDeliverableUnit's RDF/XML field "tna:iaid" EXISTS THEN
      tna:iaid
    ELSE
      ParentDeliverableUnit's DeliverableUnitRef
  ELSE
    take from Global XSLT Parameter 'parent-id'
```

#### XML Example of the mapping

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">
  <DeliverableUnits>

    <!-- The DeliverableUnit we are Processing -->
    <DeliverableUnit status="same">

      <DeliverableUnitRef>36cbed1c-2cdd-46d7-ba55-44dbf6667262</DeliverableUnitRef>
        
      <!-- Go to OTHER DeliverableUnit via it's DeliverableUnitRef -->
      <ParentRef>71937a58-8f72-47f4-a6e2-35b7b31c0b8c</ParentRef>
    </DeliverableUnit>
      
    <!-- This is the Parent DeliverableUnit -->
    <DeliverableUnit status="same">

      <DeliverableUnitRef>71937a58-8f72-47f4-a6e2-35b7b31c0b8c</DeliverableUnitRef>

      <Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
        <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
          <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
            <tna:DigitalFolder rdf:about="http://datagov.nationalarchives.gov.uk/66/FCO/37/TQL/Z">
              <tna:cataloguing>
                <tna:Cataloguing>
                  <tna:iaid rdf:datatype="xs:string">d231742b-2a10-49ce-b0ae-f4c78940b5c5</tna:iaid>
                </tna:Cataloguing>
              </tna:cataloguing>
            </tna:DigitalFolder>
          </rdf:RDF>
        </tna:metadata>
      </Metadata>
    </DeliverableUnit>

  </DeliverableUnits>
</XIP>
```

```XML
<InformationAsset>
  <IAID>36cbed1c-2cdd-46d7-ba55-44dbf6667262</IAID>
  <ParentIAID>d231742b-2a10-49ce-b0ae-f4c78940b5c5</ParentIAID>
  <!--
    If the RDF/XML Metadata tna:iaid did not exist THEN
    ParentIAID would have been: 71937a58-8f72-47f4-a6e2-35b7b31c0b8c 
  -->
</InformationAsset>
```

### Reference Element (via xip-to-bia-v4-a.xslt)

The `Reference` element is mapped from `CatalogueReference` element in
the DeliverableUnit.

However, the text is slightly modified.

A single space " " is added after the initial block of characters prior to
the first forward slash "/".

So `<CatalogueReference>FCO/37/TQM/Z</CatalogueReference>` in the XIP
document becomes `<Reference>FCO 37/TQM/Z</Reference>` in the BIA document.

### CatalogueId Element (via xip-to-bia-v4-a.xslt)

This is always hard-coded to "0"

### Language Element (via xip-to-bia-v4-a.xslt)

The `Language` element is directly sourced from the XPath location

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:language
```

The Output Element will only be produced if the Source Element also exists. 

### LegalStatus Element (via xip-to-bia-v4-a.xslt)

The XSLT looks for the presence of a `@resource` attribute on a
`tna:legalStatus` RDF/XML element at the XPath Location:

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:legalStatus
```

The XSLT then maps the value of this `@resource` attribute to
the `LegalStatus` Element based on the mapping
table below (Case Insensitive).

| tna:legalStatus/@resource contains | Maps To LegalStatus    |
|------------------------------------|------------------------|
| welsh_public_record(s)             | Welsh Public Record(s) |
| welsh_public_records               | Welsh Public Records   |
| welsh_public_record                | Welsh Public Record    | 
| not_public_record(s)               | Not Public Record(s)   |
| not_public_record                  | Not Public Record      |
| public_record(s)                   | Public Record(s)       |
| public_records                     | Public Records         | 
| public_record                      | Public Record          | 
| publicrecord                       | Public Record          |

The following source XIP XML snippet would produce 
a `<LegalStatus>Public Record(s)</LegalStatus>` element in the
BIA `InformationAsset`.



```XML
<Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
  <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
    <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
      <tna:DigitalFolder rdf:about="http://datagov.nationalarchives.gov.uk/66/FCO/37/TQM/Z">
        <tna:cataloguing>
          <tna:Cataloguing>
            <tna:legalStatus rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Public_Record(s)"/>
          </tna:Cataloguing>
        </tna:cataloguing>
      </tna:DigitalFolder>
    </rdf:RDF>
  </tna:metadata>
</Metadata>
```

Finally, the XSLT will halt execution if it does not find any
`tna:legalStatus` element present, or if there is no a corresponding
mapping for the `@resource` attribute.

### FormerReferenceDep (via xip-to-bia-v4-a.xslt)

The `FormerReferenceDep` element is directly sourced from the XPath location

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:formerReferenceDepartment
```

The Output Element will only be produced if the Source Element also exists.

### FormerReferencePro (via xip-to-bia-v4-a.xslt)

The `FormerReferencePro` element is directly sourced from the XPath location

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:formerReferenceTNA
```

The Output Element will only be produced if the Source Element also exists.

### Title Element (via xip-to-bia-v4-a.xslt)

This is sourced from either `c:titleAlternate`, `tna:curatedTitle`
or `dc:title` elements in the XIP document.

| XPath Source Location                                                   | Preference |
|-------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:titleAlternate        | 1          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:curatedTitle | 2          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:title         | 3          |

It is important to mention, that if the `dc:title` element is not
present, then no `Title` element will be created at all - even
if a `c:titleAlternate` or `tna:curatedTitle` element also exists within
the Deliverable Unit.

### MapDesignation Element (via xip-to-bia-v4-a.xslt)

This will never be produced by the XSLT.

### CreatorName Element (via xip-to-bia-v4-a.xslt)

This will never be produced by the XSLT.

### CoveringDates Element (via xip-to-bia-v4-a.xslt)

The expected format of `CoveringDates` appears to be a "Reverse Sequential Date"
OR a "Reverse Sequential Date Range".

It is possible for the XSLT to produce another format in place of this
depending on the source data.

The XSLT looks at the following XPath locations to determine the CoveringDates 

| XPath Source Location                                   | Preference | Expects                              |
|---------------------------------------------------------|------------|--------------------------------------|
| $cataloguing/tna:hearing_date                           | 1          | Slash Date                           |
| $cataloguing/tna:curatedDate                            | 2          | dateTime, raw text                   |
| $cataloguing/dc:coverage/tna:dateRange                  | 3          | raw text                             |
| $cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate | 4          | raw text                             |
| $cataloguing/dc:coverage (see dc:coverage)              | 5          | date, dateTime, slash date, raw text |
| $metadata//dc:modified                                  | 7          | dateTime                             |

$cataloguing/tna:hearing_date (expects a "slash date" like "23/04/2022")

$cataloguing/tna:curatedDate
If value is a xs:dateTime, will produce a Reverse Sequential Date
Otherwise will just pipe through the value as is

$cataloguing/dc:coverage/tna:dateRange (Passes through as is)

$cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate (Passes through as is)

IF $cataloguing/dc:coverage
start_date = $cataloguing/dc:coverage/tna:CoveringDates/tna:startDate
expects format: dateTime, date, slash date, or regular text

end_date = $cataloguing/dc:coverage/tna:CoveringDates/tna:endDate
expects format: dateTime, date, slash date, or regular text

IF end_date EXISTS, take from there
OTHERWISE IF $metadata//dc:modified EXISTS
    take from $metadata//dc:modified, expects xs:dateTime
....

IF $start_date = $end_date OR $end_date is EMPTY
    $start_date
else
    $start_date - $end_date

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

## Custom Data Types

### Reverse Sequential Date

An `xs:string` which represents a Date in the format:
```
2021 Dec 15
```

### Reverse Sequential Date Range

An `xs:string` which represents a Date Range in the format:
```
2021 Dec 15 - 2024 Jan 18
```

### Slash Date

An `xs:string` which represents a Date in the format:
```
18/01/2024
```
