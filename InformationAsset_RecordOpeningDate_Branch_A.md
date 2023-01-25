## RecordOpeningDate Element (via xip-to-bia-v4-a.xslt)

The XSLT **may** or **may not** produce a `RecordOpeningDate` element
inside an `InformationAsset` block.

The XSLT looks at 3 things when considering to produce a `RecordOpeningDate` element.

1. The `c:closureType` element, within the `DeliverableUnit` we are processing
2. The `c:closureCode` element, within the `DeliverableUnit` we are processing
3. The presence of the Global XSLT Parameter [record-opening-date](xip-to-bia-v4-a.xslt#parameters)

If a `RecordOpeningDate` element is produced, it will be in [Pretty Reverse Sequential Date](Custom-Datatypes#pretty-reverse-sequential-date) Format.

### Global XSLT Parameter "record-opening-date"

This global XSLT Parameter [record-opening-date](xip-to-bia-v4-a.xslt#parameters) is optional.
If the value is set, it should be a `xs:date`, i.e. `"2022-04-22"`.

If the Global XSLT Parameter [record-opening-date](xip-to-bia-v4-a.xslt#parameters) is not set,
it will be set to the "current date" providing the first `DeliverableUnit`'s `CatalogueReference`
in the Input XIP file is a "Born Digital Reference". i.e. the `CatalogueReference` text either
ends with `"/Z"` OR contains  the text string `"/Z/"`.

### Rules for producing a RecordOpeningDate Element

The table below shows the Conditions that are
checked by the XSLT and what is produced if those Conditions are met.

| Condition                                           | Produces                      |
|-----------------------------------------------------|-------------------------------|
 | c:closureType = **"A"** AND c:closureCode = **"0"** | See **Condtion A / 0** below  |
| c:closureType = **"R"**                             | _Produce No Element_          |
| c:closureType = **"S"**                             | _Produce No Element_          |
| c:closureType = **"T"**                             | _Produce No Element_          |
 | None of the Above                                   | Take from `c:openingDate`     | 

# Condtion A / 0

| Source Value                                                                               | Preference |
|--------------------------------------------------------------------------------------------|------------|
| [record-opening-date](xip-to-bia-v4-a.xslt#parameters) Global Parameter (expects xs:date)  | 1          | 
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:openingDate (expects xs:dateTime)        | 2          |
| today's current date                                                                       | 3          |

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