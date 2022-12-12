## IAID Element (via xip-to-bia-v4-a.xslt)

The `IAID` element's value is taken from the `tna:iaid` RDF/XML field 
located within the Cataloguing Metadata (providing it is there)
at the XPath Location:

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:iaid
```

Otherwise, if there is nothing there, then the `IAID` Element's value
is taken directly from the `DeliverableUnitRef` element of the `DeliverableUnit`
we are currently processing.

