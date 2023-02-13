## AccessRegulation and how it is built

The XSLT will create a `AccessRegulation` element based on a 
source XIP `DeliverableUnit` element at `/XIP/DeliverableUnit`.

&lt;AccessRegulation&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RelatedToIA /&gt;](#relatedtoia-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureCriterions /&gt;](#closurecriterions-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;SignedDate /&gt;](#signeddate-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ReviewDate /&gt;](#reviewdate-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ReconsiderDueInDate /&gt;](#reconsiderdueindate-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Explanation /&gt;](#explanation-element)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ProcatTitle /&gt;](#procattitle-element)<br/>
&lt;/AccessRegulation&gt;<br/>

### When is an AccessRegulation element produced?

The XSLT will only produce an `AccessRegulation` element when the
`DeliverableUnit`'s Document Closure Status is "CLOSED", i.e.

```XML
<DeliverableUnit status="same">
  <Metadata schemaURI="http://nationalarchives.gov.uk/metadata/tna#">
    <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
      <closure xmlns="http://nationalarchives.gov.uk/dri/closure" 
               resourceType="DeliverableUnit">
        <documentClosureStatus>CLOSED</documentClosureStatus>
      </closure>
    </tna:metadata>
  </Metadata>
</DeliverableUnit>
```

### RelatedToIA Element

this is sourced directly from `DeliverableUnit/DeliverableUnitRef`

### ClosureCriterions Element

The `ClosureCriterions` element has structure within it:

```XML
<ClosureCriterions>
  <ClosureCriterion>
    <ExemptionCodeId>Value taken from Source XML</ExemptionCodeId>
  </ClosureCriterion>
</ClosureCriterions>
```

The XSLT looks in one of 2 locations within the closure area, when producing
the `ExemptionCodeId`.

First for `retentionJustification` followed by `exemptionCode`.

| XPath                                                                    | Preference |
|--------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:retentionJustification | 1          |
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:exemptionCode          | 2          |

**IMPORTANT**: There can be **MULTIPLE** source `exemptionCode` elements.

In the case of multiple `exemptionCode` elements, the XSLT will produce
multiple `ClosureCriterion` blocks, e.g. 

```XML
<c:closure xmlns:c="http://nationalarchives.gov.uk/dri/closure">
  <c:exemptionCode>Value 1</c:exemptionCode>
  <c:exemptionCode>Value 2</c:exemptionCode>
  <c:exemptionCode>Value 3</c:exemptionCode>
</c:closure>
```

```XML
<ClosureCriterions>
  <ClosureCriterion>
    <ExemptionCodeId>Value 1</ExemptionCodeId>
  </ClosureCriterion>
   <ClosureCriterion>
      <ExemptionCodeId>Value 2</ExemptionCodeId>
   </ClosureCriterion>
   <ClosureCriterion>
      <ExemptionCodeId>Value 3</ExemptionCodeId>
   </ClosureCriterion>
</ClosureCriterions>
```

### SignedDate Element

The `SignedDate` element value value is sourced directly from
`DeliverableUnit/Metadata/tna:metadata/c:closure/c:exemptionAsserted`

### ReviewDate Element

The `ReviewDate` element is always produced by the XSLT as a blank node, e.g.

```XML
<ReviewDate />
```

### ReconsiderDueInDate Element

The `ReconsiderDueInDate` element value value is sourced directly from
`DeliverableUnit/Metadata/tna:metadata/c:closure/c:retentionReconsiderDate`

### Explanation Element

The `Explanation` element is always produced by the XSLT as a blank node, e.g.

```XML
<Explanation />
```

### ProcatTitle Element

The `ProcatTitle` element is always produced by the XSLT with
the hardcoded value "Exemption", e.g.

```XML
<ProcatTitle>Exemption</ProcatTitle>
```
