## InformationAsset and how it is built

`InformationAsset` elements are built primarily from
source XIP `DeliverableUnit` elements and are mapped 1 to 1.

However, different logic is chosen on exactly how to build
each `InformationAsset` depending on the presence of particular
elements / data within each source `DeliverableUnit`.

**IF** the source `DeliverableUnit` element contains a `metadata` element from the namespace `http://nationalarchives.gov.uk/metadata/tna#`, then the `InformationAsset` element will be built largely from `xip-to-bia-v4-a.xslt` [(Branch A)](InformationAsset-via-A)

**ELSE IF** the source `DeliverableUnit` element contains a `metadata` element from the namespace `http://nationalarchives.gov.uk/metadata/`, then the `InformationAsset` element will be built largely from `xip-to-bia-v4-b.xslt` (Branch B)

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">
  <DeliverableUnit>
    ...
    <Metadata>

      <!-- IF the following element exists, Use instructions from xip-to-bia-v4-a.xslt -->
      <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#" />

      <!-- ELSE IF following exists, Use instructions from xip-to-bia-v4-b.xslt -->
      <tnaxm:metadata xmlns:tnaxm="http://nationalarchives.gov.uk/metadata/" />
        
    </Metadata>
    ...
  </DeliverableUnit>
</XIP>
```
