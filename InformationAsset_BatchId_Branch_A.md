## BatchId Element (via xip-to-bia-v4-a.xslt)

The `BatchId` element is *always* produced.

It is directly taken from the `tna:batchIdentifier` element
within the `Cataloguing` area of the `DeliverableUnit` that is
currently being processed.

```XPath
XIP/DeliverableUnits/DeliverableUnit/tna:metadata//tna:Cataloguing/tna:batchIdentifier
```
