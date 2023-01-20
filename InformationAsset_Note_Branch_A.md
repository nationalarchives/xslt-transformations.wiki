## Note Element (via xip-to-bia-v4-a.xslt)

The `Note` element value
is taken directly from either the `tna:note`
or `tna:curatedDateNote` element found
within the `tna:Cataloguing` section of the
`DeliverableUnit` we are currently processing.

| XPath Location                                                              | Preference |
|-----------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:note             | 1          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:curatedDateNote  | 2          |

If neither element is found, the `Note` element
will not be produced by the XSLT.

### Sample Source XML snippet

```XML
<tna:cataloguing xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#"
                 xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">

  <tna:Cataloguing>

    <tna:note rdf:datatype="xs:string">A sample note</tna:note>

  </tna:Cataloguing>

</tna:cataloguing>
```

