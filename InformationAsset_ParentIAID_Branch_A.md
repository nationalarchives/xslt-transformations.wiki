## ParentIAID Element (via xip-to-bia-v4-a.xslt)

The XSLT tries to find a "parent" `DeliverableUnit` within the XIP by
searching for other DeliverableUnit's which have a `DeliverableUnitRef`
which matches the current DeliverableUnit's `ParentRef` field.

If it DOES find a parent `DeliverableUnit`, then the outputted `ParentIAID`
value will is taken from that Deliverable Unit's RDF/XML `tna:iaid` field,
or failing that the original `ParentRef` field reference.

If no parent `DeliverableUnit` is found at all within the source XIP file
then this value will be taken from the Global `parent-id` Parameter which is
passed to the XSLT at runtime.

###  Pseudo code/logic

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

### XML Example of the mapping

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

