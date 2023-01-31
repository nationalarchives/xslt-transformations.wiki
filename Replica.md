## Replica and how it is built

The XSLT will create a `Replica` element based on a 
source XIP `Manifestation` element at `/XIP/Manifestation`.

## Associated Deliverable Unit

There is an associated `DeliverableUnit` element with the `Manifestion` we are
processing.

The XSLT finds that by searching through all `DeliverableUnit` elements
which happen to have a `DeliverableUnitRef` equal to the `DeliverableUnitRef`
element found within this `Manifestation` element we are processing.

```XML
```

### Id Element

The `Id` element directly comes from the `ManifestationRef`
element, contained within the `Manifestation` element we are processing.

```XML
<Manifestation>
  <ManifestationRef>122a2d8c-d887-4f05-9589-c03442a001ff</ManifestationRef>
</Manifestation>
```

### RelatedToIA Element

When producing the `RelatedToIA` element, the XSLT takes the value from one of 3 places, either an `iaid` element, within
the Cataloguing Metadata of the Associated Deliverable Unit, or from the `DeliverableUnitRef` in the `Manifestation` we are processing. 

| XPath                                                                                                           | Preference |
|-----------------------------------------------------------------------------------------------------------------|------------|
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:DigitalFolder/tna:cataloguing/tna:Cataloguing/tna:iaid     | 1          |
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:BornDigitalRecord/tna:cataloguing/tna:Cataloguing/tna:iaid | 2          |
| Manifestation/DeliverableUnitRef                                                                                | 3          |

For `$DeliverableUnit`, see the "Associated Deliverable Unit" above.

### Folios element and descendant "Digital Files".

For the given `Manifestation` element we are processing (producing a `Replica`),
the XSLT **can** create a number of `DigitalFile` elements,
within `Replica/Folios/Folio/DigitalFiles`.

Each outputted `DigitalFile` element is mapped primarily from an
input XIP `File` (XPath: `/XIP/Files/File`).

The logic to select which input `File` elements are chosen to map through
into the output `DigitalFiles` section is outlined below:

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
        <!-- see Digital Files Below -->
      </DigitalFiles>
    </Folio>
  </Folios>
</Replica>
```

**TODO - Detail RELATED $digital-files**