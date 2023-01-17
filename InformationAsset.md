## InformationAsset and how it is built

Each Result `InformationAsset` element is built largely
from a Source `DeliverableUnit`.

Exactly how each `InformationAsset` is produced and the logic chosen
on how to build it differs depending on the presence of elements
within the InformationAsset.

```
= http://nationalarchives.gov.uk/metadata/
tna = http://nationalarchives.gov.uk/metadata/tna#
```

* **If** the `DeliverableUnit` element contains a `metadata` element in the namespace `http://nationalarchives.gov.uk/metadata/tna#`, the `InformationAsset` element will be built largely from [xip-to-bia-v4-a.xslt (Branch A)](InformationAsset-via-A)
* **Else If** the `DeliverableUnit` element contains a `metadata` element in the namespace `http://nationalarchives.gov.uk/metadata/`, the `InformationAsset` element will be built largely from xip-to-bia-v4-b.xslt (Branch B)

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
