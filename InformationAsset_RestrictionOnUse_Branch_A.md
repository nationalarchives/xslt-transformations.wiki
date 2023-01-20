## RestrictionOnUse Element (via xip-to-bia-v4-a.xslt)

Within the `DeliverableUnit` we are processing,
the XSLT looks at two places within the `tna:Cataloguing`
to produce the `RestrictionOnUse` element, namely
`tna:restrictionOnUse` and `dc:rights`.

| XPath                                                                        | Preference |
|------------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:restrictionOnUse  | 1          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:rights             | 2          |

* If the `tna:restrictionOnUse` element is found,
the XSLT will simply take and use the text content
from that element, as is.
* Otherwise, if the Dublin Core `dc:rights` element
is found, there is additional logic which
is covered in the section below.
* If neither element is found, a `RestrictionOnUse` element will not be produced

### Producing a RestrictionOnUse from 1 or more dc:rights element(s)

The XSLT performs the following: 

* Concatenates all `dc:rights` resource values together
* Strips the National Archives RDF URI prefix `http://datagov.nationalarchives.gov.uk/resource/`
* Converts remaining underscores "`_`" in the resource URI to a spaces "` `"
* Separates Individual Rights Entities by commas `Entity 1, Entity 2, Entity 3`
* Prefixes all of this with the  string "`Copyright: `"
* A `RestrictionOnUse` element **will not be produced** if a single `dc:rights` resource URIs (Attribute) OR inner text values contain the word "`Crown`".   

#### Example 1 (Before and After), THREE dc:rights elements

Source XML Content:

```XML
<DeliverableUnit xmlns="http://www.tessella.com/XIP/v4"
                 
                 xmlns:dc="http://purl.org/dc/terms/">
  <Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
    <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
      <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
        <tna:DigitalFolder rdf:about="http://datagov.nationalarchives.gov.uk/66/FCO/37/TQM/Z">
          <tna:cataloguing>
            <tna:Cataloguing>
              <dc:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Matchbox_Corp"/>
              <dc:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/XML_London"/>
              <dc:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Acme_Limited"/>
            </tna:Cataloguing>
          </tna:cataloguing>
        </tna:DigitalFolder>
      </rdf:RDF>
    </tna:metadata>
  </Metadata>
</DeliverableUnit>
```

Result XML Content:

```XML
<RestrictionOnUse>Copyright: Matchbox Corp, XML London, Acme Limited</RestrictionOnUse>
```

#### Example 2 (Before and After), ONE dc:rights element

Source XML Content:

```XML
<DeliverableUnit xmlns="http://www.tessella.com/XIP/v4"
                 
                 xmlns:dc="http://purl.org/dc/terms/">
  <Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
    <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
      <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
        <tna:DigitalFolder rdf:about="http://datagov.nationalarchives.gov.uk/66/FCO/37/TQM/Z">
          <tna:cataloguing>
            <tna:Cataloguing>
              <dc:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/XML_London"/>
            </tna:Cataloguing>
          </tna:cataloguing>
        </tna:DigitalFolder>
      </rdf:RDF>
    </tna:metadata>
  </Metadata>
</DeliverableUnit>
```

Result XML Content:

```XML
<RestrictionOnUse>Copyright: XML London</RestrictionOnUse>
```

#### Where RestrictionOnUse is NOT Produced

The `RestrictionOnUse` element will NOT be produced
if any `dc:rights` resource URIs or text values contain the
word "`Crown`".

```XML
<!-- RestrictionOnUse will NOT be produced, see Attribute: -->
<dc:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Crown_copyright" />

<!-- RestrictionOnUse will NOT be produced, see Text Value -->
<dc:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/XML_London">Hello Crown World</dc:rights>
```
