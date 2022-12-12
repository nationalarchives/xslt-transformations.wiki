## LegalStatus Element (via xip-to-bia-v4-a.xslt)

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

