## SourceLevelId Element (via xip-to-bia-v4-a.xslt)

The `SourceLevelId` element's value will be either 3, 6, 7 or empty.

Within the Metadata / `tna:Cataloguing` element, the XSLT looks for the
presence of an RDF/XML element, one of `tna:itemIdentifier`, 
`tna:pieceIdentifier` or `tna:seriesIdentifier`.

If it finds none of these elements present, then it produce an
empty `<SourceLevelId />` element.  

| Mapping Condition              | SourceLevelId |
|--------------------------------|---------------|
| if tna:itemIdentifier exists   | 7             |
| if tna:pieceIdentifier exists  | 6             |
| if tna:seriesIdentifier exists | 3             |
| Fallback / Defaults to         | empty value   |

