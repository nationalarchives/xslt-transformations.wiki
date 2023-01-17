## CorporateNames Element (via xip-to-bia-v4-a.xslt)

The `CorporateNames` element and it's content
directly derives from the `tna:corporateBody` element
in the Cataloguing area of the `DeliverableUnit` that is
currently being processed.

```XPath
XIP/DeliverableUnits/DeliverableUnit/tna:metadata//tna:Cataloguing/tna:corporateBody
```

The Output element won't appear if the Source Element does not exist.

When the Source element does exist, it will always produce
a `CorporateName` and `Corporate_Body_Name_Text` descendents.

### Source Input Example

```XML
<tna:cataloguing>
  <tna:Cataloguing>
    <tna:corporateBody>The National Archives</tna:corporateBody>
  </tna:Cataloguing>
</tna:cataloguing>
```

### Result Output Example

```XML
<CorporateNames>
  <CorporateName>
    <Corporate_Body_Name_Text>The National Archives</Corporate_Body_Name_Text>
  </CorporateName>
</CorporateNames>
```