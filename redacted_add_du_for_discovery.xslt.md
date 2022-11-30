# redacted_add_du_for_discovery.xslt

## Document Status: WORK IN PROGRESS

## High Level View

* This XSLT enriches / adds to XIP documents
* Adds extra "Deliverable Unit" items to a XIP document
* New "Deliverable Unit" are derived / created from
    * "Redacted File" items within "Deliverable Units"
    * The original content of the Deliverable Unit which contained the Redacted File
* Amount of Deliverable Unit's Added are 1:1 to the Redacted Files found

## Additional Comment found in XSLT file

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

# Medium Level View

The XSLT looks for the presence of `hasRedactedFile` elements
within a `DeliverableUnit` element.

For every `hasRedactedFile` element found, the XSLT will produce
an additional `DeliverableUnit` element, before copying the original
`DeliverableUnit`.

* If a `DeliverableUnit` possesses 2 `hasRedactedFile` elements, then
* A total of 3 `DeliverableUnit` elements will be produced
* First 2 `DeliverableUnit` elements based on the Redacted Files AND original DeliverableUnit content
* The last being the original `DeliverableUnit` element / content itself.

The XSLT looks for the presence of `hasRedactedFile` elements
within `DeliverableUnit` at the path:

```
/XIP/DeliverableUnits/DeliverableUnit/Metadata/
metadata/RDF/BornDigitalRecord/digitalFile/
DigitalFile/hasRedactedFile
```

A total of 3 `DeliverableUnit` Elements would be produced from the
following XML Fragment,

* The 1st based on "PATH/TO/FILE_Y.pdf"
* The 2nd based on "PATH/TO/FILE_Z.pdf"
* The 3rd a straight copy of the original `DeliverableUnit`

```XML
 <XIP>
   <DeliverableUnits>
     <DeliverableUnit>
       <Metadata>
         <metadata>
           <RDF>
             <tna:BornDigitalRecord>
               <tna:digitalFile>
                 <tna:DigitalFile>
                   <dcterms:modified rdf:datatype="xs:dateTime">1992-10-26T23:00:00</dcterms:modified>
                   <tna:filePathAndName rdf:datatype="xs:string">PATH/TO/FILE_X.doc</tna:filePathAndName>
                   <tna:hasRedactedFile rdf:datatype="xs:string">PATH/TO/FILE_Y.pdf</tna:hasRedactedFile>
                   <tna:hasRedactedFile rdf:datatype="xs:string">PATH/TO/FILE_Z.pdf</tna:hasRedactedFile>
                 </tna:DigitalFile>
               </tna:digitalFile>
             </tna:BornDigitalRecord>
           </RDF>
         </metadata>
       </Metadata>
     </DeliverableUnit>
   </DeliverableUnits>
</XIP>
```

## Detailed Logic for New DeliverableUnit

The following XML fragment details the Logic in the XSLT
for Producing and adding the new `DeliverableUnit` Elements
to the XIP document.

As explained earlier, each new `DeliverableUnit` Element is
produced based on a `RedactedFileName` held within a
`DeliverableUnit` element. 

```XML
<DeliverableUnit
  xmlns="http://www.tessella.com/XIP/v4"
  xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#"
  xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
    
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
    <tna:metadata>
      <rdf:RDF>
        <tna:BornDigitalRecord>
          <tna:cataloguing>
            <tna:Cataloguing>
              <!--
                1. Copy All Original RDF/XML Elements,
                   Up Until the Element "heldBy".
                   Two examples of this RDF/XML data is included below
              -->
              <tna:collectionIdentifier rdf:datatype="xs:string">FOCOM</tna:collectionIdentifier>
              <tna:batchIdentifier rdf:datatype="xs:string">FCO37Y21HB002</tna:batchIdentifier>
                      
               <!--
                 2. Hard Code/Write Out the tna:heldBy Element
               -->
               <tna:heldBy>The National Archives, Kew</tna:heldBy>
                      
               <!--
                 3.  Copy All Original RDF Elements,
                     AFTER the original Element "heldBy".
               -->
               </tna:Cataloguing>
             </tna:cataloguing>
           </tna:BornDigitalRecord>
         </rdf:RDF>
          
         <!--
           Finally, the "closure" element is NOT copied from
           the original "DeliverableUnit" element we were focusing
           on, but instead we copy the closure from a File element
           else-where in the XIP File at the XPath: XIP/Files/File.
            
           The closure comes from the "File" element, whose
           FileName and WorkingPath match the Redacted File Name
           We are currently processing.
           
           Below is an example of taking that copy from the File
           Location. 
        -->
        <closure xmlns="http://nationalarchives.gov.uk/dri/closure"
                 resourceType="File">
          <uuid>6779ff71-46ab-486a-a47b-1f8d22de0402</uuid>
          <documentClosureStatus>CLOSED</documentClosureStatus>
          <closureType>F</closureType>
          <closureCode>61</closureCode>
          <closurePeriod>61</closurePeriod>
          <openingDate>2053-10-27T23:00:00Z</openingDate>
          <startDate>1992-10-26T23:00:00Z</startDate>
          <exemptionCode>27(1)</exemptionCode>
          <exemptionAsserted>2021-05-31T00:00:00</exemptionAsserted>
          <titleClosureStatus>OPEN</titleClosureStatus>
        </closure>
      </tna:metadata>
  </Metadata>

  <!--
    Copy ALL original elements AFTER the original Metadata
    element from the original DeliverableUnit.
  -->
  <AccessReviewEvent /> <!-- Takes a Copy, If Present -->
  <DeliverableUnitComponent /> <!-- Takes a Copy, If Present -->
  <BaseVersion /> <!-- Takes a Copy, If Present -->
  <CurrentVersion /> <!-- Takes a Copy, If Present -->
  <Identifier /> <!-- Takes a Copy, If Present -->
  <Classification /> <!-- Takes a Copy, If Present -->

</DeliverableUnit>
```

### Updating xip:Manifestation/xip:DeliverableUnitRef


