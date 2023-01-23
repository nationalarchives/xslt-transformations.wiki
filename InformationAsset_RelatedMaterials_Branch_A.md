## RelatedMaterials Element (via xip-to-bia-v4-a.xslt)

The `RelatedMaterials` element is taken directly from either
`tna:relatedMaterial` or `dc:relation` elements found within the 
Cataloguing section of the `DeliverableUnit` we are currently processing.

**IMPORTANT**: The value is placed in `RelatedMaterial` / `Description`. 

| XPath                                                                      | Preference |
|----------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:relatedMaterial | 1          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:relation         | 2          |

If neither `tna:relatedMaterial` or `dc:relation` elements
exist, then the `RelatedMaterials` element and it's descendents will
not be produced.

### Example of a produced RelatedMaterials element block 

```XML
<RelatedMaterials>
  <RelatedMaterial>
    <Description>Content taken from either tna:relatedMaterial or dc:relation</Description>
  </RelatedMaterial>
</RelatedMaterials>
```
