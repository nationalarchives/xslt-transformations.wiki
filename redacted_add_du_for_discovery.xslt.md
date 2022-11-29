# redacted_add_du_for_discovery.xslt

## Document Status: WORK IN PROGRESS

This stylesheet is based completely on template matching and is designed to separate out those
SIPs that contain new style RDF/XML metdata from those that contain old style XML metadata.
The old style metadata will only appear in Home Guard records and possibly Leveson Inquiry records.
The separation occurs in the DeliverableUnit match template and if old style metadata is detected
processing is passed off to xip-to-bia-v4-b.xslt. Otherwise named templates in
xip-to-bia-v4-templates.xslt or functions in xip-to-bia-v4-functions.xslt

## Transform Info

| Name            | Value              |
|-----------------|--------------------|
| Type            | Identity Transform |
| Input Document  | XIP Document       |
| Result Document | XIP Document       |
| Parameters      | No Parameters      |

## More detailed logic

### Adds DeliverableUnit entries

The XSLT looks for the presence of `hasRedactedFile` elements
within a `DeliverableUnit` element.

For every `hasRedactedFile` element found, the XSLT will produce
an additional `DeliverableUnit` element, before copying the original
`DeliverableUnit`.

So if a `DeliverableUnit` possesses 2 `hasRedactedFile` elements,
then a total of 3 `DeliverableUnit` elements will be produced in
the result XML document for that original `DeliverableUnit` element.

The XSLT looks for the presence of `hasRedactedFile` elements
within `DeliverableUnit` at the path:

```XML
 <XIP>
   <DeliverableUnits>
     <DeliverableUnit>
       <Metadata>
         <metadata>
           <RDF>
             <BornDigitalRecord>
               <digitalFile>
                 <DigitalFile>
                   <hasRedactedFile>
```

#### NEW DeliverableUnit Elements Added Logic

```XML
<DeliverableUnit namespace="http://www.tessella.com/XIP/v4">
    
  <!--
    Creates a new DeliverableUnitRef element,
    This combines the original DeliverableUnitRef element
    along with the Index Number of the RedactedFileName we're
    Currently Processing.
    
    The example Below would be Processing the Second
    RedactedFileName 
  -->
  <DeliverableUnitRef>987bf7ed-69e0-4058-ac59-b307ac3bb838_2</DeliverableUnitRef>

  <!--
    Copy ALL original elements after the DeliverableUnitRef
    element TO and Including the DigitalSurrogate Element.
  -->
  <CollectionRef /> <!-- Takes a Copy, If Present -->
  <RecordSeriesRef /> <!-- Takes a Copy, If Present -->
  <AccessionRef /> <!-- Takes a Copy, If Present -->
  <AccumulationRef /> <!-- Takes a Copy, If Present -->
  <ParentRef /> <!-- Takes a Copy, If Present -->
  <DigitalSurrogate /> <!-- Takes a Copy, If Present -->

  <!--
    Create a new CatalogueReference element, combing the
    original CatalogueReference element e.g. "FCO/37/TJ2/Z"
    with the Number Index of the RedactedFileName we're
    Currently Processing, the Example Below would be
    Processing the Second RedactedFileName.
    Notice the suffix "/2"
  -->
  <CatalogueReference>FCO/37/TJ2/Z/2</CatalogueReference>
    
  <!--
    Copy ALL original elements AFTER CatalogueReference and
    BEFORE Metadata
  -->
  <ScopeAndContent /> <!-- Takes a Copy, If Present -->
  <ClosureStatus /> <!-- Takes a Copy, If Present -->
  <ClosureType /> <!-- Takes a Copy, If Present -->
  <ClosureCode /> <!-- Takes a Copy, If Present -->
  <CoverageFrom /> <!-- Takes a Copy, If Present -->
  <CoverageTo /> <!-- Takes a Copy, If Present -->
  <Title /> <!-- Takes a Copy, If Present -->
  <CreatorCorporateBodyRef /> <!-- Takes a Copy, If Present -->
  <CreatorPersonRef /> <!-- Takes a Copy, If Present -->
  <CorporateBodyRef /> <!-- Takes a Copy, If Present -->
  <PersonRef /> <!-- Takes a Copy, If Present -->
  <SubjectRef /> <!-- Takes a Copy, If Present -->
  <PlaceRef /> <!-- Takes a Copy, If Present -->
  <Arrangement /> <!-- Takes a Copy, If Present -->
  <AccessRestrictions /> <!-- Takes a Copy, If Present -->
  <RecordOpeningDate /> <!-- Takes a Copy, If Present -->
  <Language /> <!-- Takes a Copy, If Present -->
  <TypeRef /> <!-- Takes a Copy, If Present -->
  <FormerExternalRef /> <!-- Takes a Copy, If Present -->
  <FormerInternalRef /> <!-- Takes a Copy, If Present -->
  <SecurityTag /> <!-- Takes a Copy, If Present -->
    
  <!--
    Create a new Metadata element
  -->
  <Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
    <!-- WORK IN PROGRESS -->
  </Metadata>
    
</DeliverableUnit>
```


### Updating xip:Manifestation/xip:DeliverableUnitRef


