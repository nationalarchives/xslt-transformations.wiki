## AccessRegulation and how it is built

The XSLT will create a `AccessRegulation` element based on a 
source XIP `DeliverableUnit` element at `/XIP/DeliverableUnit`.

&lt;AccessRegulation&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RelatedToIA /&gt;](#RelatedToIA)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureCriterions /&gt;](#ClosureCriterions)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;SignedDate /&gt;](#SignedDate)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ReviewDate /&gt;](#ReviewDate)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ReconsiderDueInDate /&gt;](#ReconsiderDueInDate)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Explanation /&gt;](#Explanation)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ProcatTitle /&gt;](#ProcatTitle)<br/>
&lt;/AccessRegulation&gt;<br/>

### RelatedToIA Element

this is sourced directly from `DeliverableUnit/DeliverableUnitRef`

### ClosureCriterions Element

The `ClosureCriterions` element has structure within it:

```XML
<ClosureCriterions>
  <ClosureCriterion>
    <ExemptionCodeId>Value taken from Source XML</ExemptionCodeId>
  </ClosureCriterion>
</ClosureCriterions>
```

The XSLT looks in one of 2 locations within the closure area, when producing
the `ExemptionCodeId`.

First for `retentionJustification` followed by `exemptionCode`.

| XPath                                                                    | Preference |
|--------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:retentionJustification | 1          |
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:exemptionCode          | 2          |

**IMPORTANT**: There can be **MULTIPLE** source `exemptionCode` elements.

In the case of multiple `exemptionCode` elements, the XSLT will produce
multiple `ClosureCriterion` blocks, e.g. 

```XML
<c:closure xmlns:c="http://nationalarchives.gov.uk/dri/closure">
  <c:exemptionCode>Value 1</c:exemptionCode>
  <c:exemptionCode>Value 2</c:exemptionCode>
  <c:exemptionCode>Value 3</c:exemptionCode>
</c:closure>
```

```XML
<ClosureCriterions>
  <ClosureCriterion>
    <ExemptionCodeId>Value 1</ExemptionCodeId>
  </ClosureCriterion>
   <ClosureCriterion>
      <ExemptionCodeId>Value 2</ExemptionCodeId>
   </ClosureCriterion>
   <ClosureCriterion>
      <ExemptionCodeId>Value 3</ExemptionCodeId>
   </ClosureCriterion>
</ClosureCriterions>
```

### SignedDate Element
### ReviewDate Element
### ReconsiderDueInDate Element
### Explanation Element
### ProcatTitle Element


## <a id="AssociatedDeliverableUnit"></a>Associated Deliverable Unit

There is an associated `DeliverableUnit` element with the `Manifestion` we are
processing.

The XSLT chooses that by finding the `DeliverableUnit` element
which happens to have a `DeliverableUnitRef` equal to the `DeliverableUnitRef`
element found within the `Manifestation` element we are processing.

```XML
```

### <a id="Id"></a>Id Element

The `Id` element directly comes from the `ManifestationRef`
element, contained within the `Manifestation` element we are processing.

```XML
<Manifestation>
  <ManifestationRef>122a2d8c-d887-4f05-9589-c03442a001ff</ManifestationRef>
</Manifestation>
```

### <a id="RelatedToIA"></a>RelatedToIA Element

When producing the `RelatedToIA` element, the XSLT takes the value from one of 3 places, either an `iaid` element, within
the Cataloguing Metadata of the Associated Deliverable Unit, or from the `DeliverableUnitRef` in the `Manifestation` we are processing. 

| XPath                                                                                                           | Preference |
|-----------------------------------------------------------------------------------------------------------------|------------|
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:DigitalFolder/tna:cataloguing/tna:Cataloguing/tna:iaid     | 1          |
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:BornDigitalRecord/tna:cataloguing/tna:Cataloguing/tna:iaid | 2          |
| Manifestation/DeliverableUnitRef                                                                                | 3          |

For `$DeliverableUnit`, see the [Associated Deliverable Unit](#AssociatedDeliverableUnit) above.

### <a id="DigitalFiles"></a> Digital Files (Descendant of Folios Element).

For the given `Manifestation` element we are processing (producing a `Replica`),
the XSLT **can** create a number of [DigitalFile](DigitalFile) elements,
within `Replica/Folios/Folio/DigitalFiles`.

Each outputted [DigitalFile](DigitalFile) element is mapped primarily from an
input XIP `File` (XPath: `/XIP/Files/File`).

The logic to select which input `File` elements are chosen to map through
to output [DigitalFile](DigitalFile) elements is outlined below:

1. Take the value `ManifestationFile/FileRef` value within the `Manifestation`
   element we are processing, let's call this `$ManifestationFileRef`.

2. Find all `File` elements, where the File's child `FileRef` element
   is equal to `$ManifestationFileRef` **AND** the `File` element
   has a child element `Directory` set to `false`, i.e. `<Directory>false</Directory>`

```XML
<Replica>
  <Id>122a2d8c-d887-4f05-9589-c03442a001ff</Id>
  <RelatedToIA>$IAID</RelatedToIA>
  <Folios>
    <Folio>
      <FolioId>$IAID</FolioId>
      <DigitalFiles>
        <!-- List of DigitalFile Elements -->
      </DigitalFiles>
    </Folio>
  </Folios>
</Replica>
```

