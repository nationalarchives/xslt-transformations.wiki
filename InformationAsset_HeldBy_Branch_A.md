## HeldBy Element (via xip-to-bia-v4-a.xslt)

The `HeldBy` Element is sourced directly from the XPath:

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:heldBy
```

If the `tna:heldBy` element does not exist,
the `HeldBy` Element will not be produced in the result BIA document.

Interestingly, the `HeldBy` Element produced by the XSLT,
has a child `HeldBy` Element and a `Corporate_Body_Name_Text`
element within that, the following example XML snippet shows
some sample output:

## Result XML

```XML
<HeldBy>
  <HeldBy>
    <Corporate_Body_Name_Text>The National Archives, Kew</Corporate_Body_Name_Text>
  </HeldBy>
</HeldBy>
```