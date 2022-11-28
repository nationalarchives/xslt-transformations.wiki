# redacted_add_du_for_discovery.xslt

## Document Status: WORK IN PROGRESS

This stylesheet is based completely on template matching and is designed to separate out those
SIPs that contain new style RDF/XML metdata from those that contain old style XML metadata.
The old style metadata will only appear in Home Guard records and possibly Leveson Inquiry records.
The separation occurs in the DeliverableUnit match template and if old style metadata is detected
processing is passed off to xip-to-bia-v4-b.xslt. Otherwise named templates in
xip-to-bia-v4-templates.xslt or functions in xip-to-bia-v4-functions.xslt

## Transform Info

| Name            | Value              |
|-----------------|--------------------|
| Type            | Identity Transform |
| Input Document  | XIP Document       |
| Result Document | XIP Document       |
| Parameters      | No Parameters      |

## More detailed logic

### Adds DeliverableUnit entries

The XSLT looks for the presence of `hasRedactedFile` elements
within a `DeliverableUnit` element.

For every `hasRedactedFile` element found, the XSLT will produce
an additional `DeliverableUnit` element, before copying the original
`DeliverableUnit`.

So if a `DeliverableUnit` possesses 2 `hasRedactedFile` elements,
then a total of 3 `DeliverableUnit` elements will be produced in
the result XML document for that original `DeliverableUnit` element.

The XSLT looks for the presence of `hasRedactedFile` elements
within `DeliverableUnit` at the path:

```XML
 <XIP>
   <DeliverableUnits>
     <DeliverableUnit>
       <Metadata>
         <metadata>
           <RDF>
             <BornDigitalRecord>
               <digitalFile>
                 <DigitalFile>
                   <hasRedactedFile>
```

### Updating xip:Manifestation/xip:DeliverableUnitRef


