## Reference Element (via xip-to-bia-v4-a.xslt)

The `Reference` element is mapped from `CatalogueReference` element in
the DeliverableUnit.

However, the text is slightly modified.

A single space " " is added after the initial block of characters prior to
the first forward slash "/".

So `<CatalogueReference>FCO/37/TQM/Z</CatalogueReference>` in the XIP
document becomes `<Reference>FCO 37/TQM/Z</Reference>` in the BIA document.

