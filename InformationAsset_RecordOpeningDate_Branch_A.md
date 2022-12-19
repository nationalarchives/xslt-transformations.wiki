## RecordOpeningDate Element (via xip-to-bia-v4-a.xslt)

The XSLT **may** or **may not** produce a `RecordOpeningDate` element
inside an `InformationAsset` block.

The XSLT looks the `c:closureType` and `c:closureCode` elements
within the `DeliverableUnit` block we are processing,
as well as presence of the Global XSLT Parameter `record-opening-date`
to determine what will be produced, if anything.

### Global XSLT Parameter "record-opening-date"

This global XSLT Parameter `record-opening-date` is optional. If the value is set, it should be a `xs:date`, i.e. `"2022-04-22"`.

If the Global XSLT Parameter `record-opening-date` is not set,
it will be set to the "current date" providing the first `DeliverableUnit`'s `CatalogueReference`
in the Input XIP file is a "Born Digital Reference".

i.e. the `CatalogueReference` text either ends with `"/Z"` OR contains
the text string `"/Z/"`.

### Rules for producing a RecordOpeningDate

The table below shows the Conditions that are
checked by the XSLT and what is produced if those Conditions are met.

| Condition                                            | Produces                     |
|------------------------------------------------------|------------------------------|
 | c:closureType = **"A"** AND c:closureCode = **"0"**  | See **Condtion A / 0** below |
| c:closureType = **"R"**                              | Produce No Element           |
| c:closureType = **"S"**                              | Produce No Element           |
| c:closureType = **"T"**                              | Produce No Element           |
 | None of the Above                                    | Take from c:openingDate      | 

# Condtion A / 0

| Source Value                               | Preference              |
|--------------------------------------------|-------------------------|
| **"record-opening-date"** Global Parameter | 1                       | 
| c:closureType = **"R"**                    | Produce No Element      |
| c:closureType = **"S"**                    | Produce No Element      |
| c:closureType = **"T"**                    | Produce No Element      |
| None of the Above                          | Take from c:openingDate | 

```
    <xsl:param name="record-opening-date">
        <xsl:if test="fc:isBornDigitalReference(xip:XIP/xip:DeliverableUnits/xip:DeliverableUnit[1]/xip:CatalogueReference)">
            <xsl:value-of select="current-date()"></xsl:value-of>
        </xsl:if>
    </xsl:param>


        IF $closure/c:closureType/text()[.='A'] AND $closure/c:closureCode/text()[.='0']
		  IF $record-opening-date IS a xs:date
		    take $record-opening-date -> TO REVERSE Sequential Date
		  ELSE IF $closure/c:openingDate is a xs:dateTime
         	    take $closure/c:openingDate (as dateTime) -> TO REVERSE Sequential Date
		  ELSE
		    take Current DateTime -> TO REVERSE Sequential Date
                ELSE IF $closure/c:closureType/text()[.='R']
		  EMIT NO ELEMENT
		ELSE IF $closure/c:closureType/text()[.='S']
		  EMIT NO ELEMENT
                ELSE IF $closure/c:closureType/text()[.='T']
		  EMIT NO ELEMENT
		ELSE
		  IF $closure/c:openingDate ne ''
		    take $closure/c:openingDate -> TO REVERSE Sequential Date
```

The `RecordOpeningDate` element is directly sourced from the XPath location

```XPath
DeliverableUnit/Metadata/tna:metadata/c:closure/c:closureType
```

### Sample XML Snippet containing a `closureType`

```XML
<DeliverableUnit status="same">
  <Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
    <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">

      <c:closure xmlns:c="http://nationalarchives.gov.uk/dri/closure"
                 resourceType="DeliverableUnit">
		 
        <c:uuid>883dc485-4e20-46e0-b79a-57779e7957e0</c:uuid>
        <c:documentClosureStatus>OPEN</c:documentClosureStatus>
        <c:closureType>A</c:closureType>
        <c:closureCode>0</c:closureCode>
        <c:closurePeriod>0</c:closurePeriod>
        <c:openingDate>2022-05-05T08:28:46.249Z</c:openingDate>
        <c:titleClosureStatus>OPEN</c:titleClosureStatus>

      </c:closure>

    </tna:metadata>
  </Metadata>
</DeliverableUnit>
```
