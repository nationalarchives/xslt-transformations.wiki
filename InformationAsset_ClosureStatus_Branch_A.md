## ClosureStatus Element (via xip-to-bia-v4-a.xslt)

The XSLT looks at the presence of 3 items within a `c:closure`
element, when determining how a `ClosureStatus` element will be produced.

| Item Name                      | XPath Location                                                             |
|--------------------------------|----------------------------------------------------------------------------|
| **Document Closure Status**    | DeliverableUnit/Metadata/tna:metadata/c:closure/c:documentClosureStatus    |
| **Description Closure Status** | DeliverableUnit/Metadata/tna:metadata/c:closure/c:descriptionClosureStatus |
| **Title Closure Status**       | DeliverableUnit/Metadata/tna:metadata/c:closure/c:titleClosureStatus       | 

## Logic

The XSLT uses the Logic Below for determining the Output Value of the `ClosureStatus` Element.

| Condition                                                                                                                                                                                                                                                                         | Produces Text Value |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| _(_ **Document Closure Status** = `"OPEN"` **_AND_**<br/>_(_ **Description Closure Status** = `"OPEN"` **_OR_**<br/>**Description Closure Status** = `""` _)_ _)_<br/>**_AND_**<br/>**_(_ Title Closure Status** = `"OPEN"` **_OR_**<br/>**Title Closure Status** = `""` _)_      | **0**               |
| **Document Closure Status** = `"CLOSED"` **_AND_**<br/>_(_ **Description Closure Status** = `"OPEN"` **_OR_**<br/>**Title Closure Status** = `"OPEN"` _)_                                                                                                                         | **D**               |
| **Document Closure Status** = `"CLOSED"` **_AND_**<br/>_(_ **Description Closure Status** = `"CLOSED"` **_OR_**<br/>**Description Closure Status** = `""` _)_ **_AND_**<br/>_(_ **Title Closure Status** = `"CLOSED"` **_OR_**<br/>**Title Closure Status** = `""` _)_            | **C**               |
| None of the above                                                                                                                                                                                                                                                                 | **UNKNOWN**         |

### Sample Source XIP DeliverableUnit with a Closure

## Sample Source XIP XML content

```XML
<DeliverableUnit xmlns="http://www.tessella.com/XIP/v4">
  <Metadata>
    <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
      <closure xmlns="http://nationalarchives.gov.uk/dri/closure"
               resourceType="DeliverableUnit">
        <uuid>883dc485-4e20-46e0-b79a-57779e7957e0</uuid>
        <documentClosureStatus>OPEN</documentClosureStatus>
        <closureType>A</closureType>
        <closureCode>0</closureCode>
        <closurePeriod>0</closurePeriod>
        <openingDate>2022-05-05T08:28:46.249Z</openingDate>
        <titleClosureStatus>OPEN</titleClosureStatus>
      </closure>
    </tna:metadata>
  </Metadata>
</DeliverableUnit>
```