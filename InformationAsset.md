## InformationAsset and how it is built

An `InformationAsset` element is created largely from a `DeliverableUnit`.

Exactly how the `InformationAsset` is produced and the logic chosen
on how to build it differs, depending on the presence of elements.

* **If** the `DeliverableUnit` element contains a `tnaxm:metadata` element, the `InformationAsset` element will be built largely from `xip-to-bia-v4-b.xslt`
* **Else If** the `DeliverableUnit` element contains a `tna:metadata` element, the `InformationAsset` element will be built largely from `xip-to-bia-v4-a.xslt`

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">
  <DeliverableUnit>
    ...
      <Metadata>
        
        <!-- If following exists, Use instructions from xip-to-bia-v4-b.xslt -->
        <tnaxm:metadata xmlns:tnaxm="http://nationalarchives.gov.uk/metadata/" />
        
        <!-- ELSE IF the following element exists, Use instructions from xip-to-bia-v4-a.xslt -->
        <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#" />
      </Metadata>
    ...
  </DeliverableUnit>
</XIP>
```
