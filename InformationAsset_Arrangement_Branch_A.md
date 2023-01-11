## Arrangement Element (via xip-to-bia-v4-a.xslt)

An `Arrangement` element will be produced, providing the
`CatalogueReference` element within the `DeliverableUnit`
either

1. Ends with a `"Z"` character
2. Contains a `"Z"` character followed by a / then a number between 0 and 9, e.g. `"ABC/Z/5"`

The following `CatalogueReference`, would trigger an `Arrangement` to be produced.

```XML
<DeliverableUnits>
  <DeliverableUnit status="same">
    ...
    <CatalogueReference>FCO/37/TQM/Z/5</CatalogueReference>
    ...
  </DeliverableUnit>
</DeliverableUnits>
```

## Hard-coded Output

If the `Arrangement` Element is produced, it will always have the same hardcoded value:

```XML
  <Arrangement>This born digital record was arranged under the following file structure: </Arrangement>
```
