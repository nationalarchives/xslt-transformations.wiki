## Replica and how it is built

The XSLT will create a `Replica` element based on a 
source XIP `Manifestation` element at `/XIP/Manifestation`.

&lt;Replica&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Id /&gt;](#id-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RelatedToIA /&gt;](#relatedtoia-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Folios&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;Folio&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;FolioId /&gt;](#folioid-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFiles&gt;](#digital-files-descendant-of-folios-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;!-- List of [DigitalFile](DigitalFile) Elements --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;/DigitalFiles&gt;](#digital-files-descendant-of-folios-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Folio&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/Folios&gt;<br/>
&lt;/Replica&gt;<br/>

## When is a Replica element produced?

A `Replica` element will be produced when there is 
at least one source `/XIP/Files/File` element which
[passes the criteria](#digital-files-descendant-of-folios-element)
detailed below, resulting in an output
[DigitalFile](DigitalFile) element.

## Associated Deliverable Unit

There is an associated `DeliverableUnit` element with the `Manifestion` we are
processing.

The XSLT chooses that by finding the `DeliverableUnit` element
which happens to have a `DeliverableUnitRef` equal to the `DeliverableUnitRef`
element found within the `Manifestation` element we are processing.

### <a id="Id"></a>Id Element

The `Id` element directly comes from the `ManifestationRef`
element, contained within the `Manifestation` element we are processing.

```XML
<Manifestation>
  <ManifestationRef>122a2d8c-d887-4f05-9589-c03442a001ff</ManifestationRef>
</Manifestation>
```

### RelatedToIA Element

When producing the `RelatedToIA` element, the XSLT takes the value from one of 3 places, either an `iaid` element, within
the Cataloguing Metadata of the [Associated Deliverable Unit](#associated-deliverable-unit), or from the `DeliverableUnitRef` in the `Manifestation` we are processing. 

| XPath                                                                                                           | Preference |
|-----------------------------------------------------------------------------------------------------------------|------------|
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:DigitalFolder/tna:cataloguing/tna:Cataloguing/tna:iaid     | 1          |
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:BornDigitalRecord/tna:cataloguing/tna:Cataloguing/tna:iaid | 2          |
| Manifestation/DeliverableUnitRef                                                                                | 3          |

For `$DeliverableUnit`, see the [Associated Deliverable Unit](#associated-deliverable-unit) above.

### FolioId Element

The value of `FolioId` will be exactly 
the same value as the [RelatedToIA](#relatedtoia-element)

### Digital Files (Descendant of Folios Element).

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
