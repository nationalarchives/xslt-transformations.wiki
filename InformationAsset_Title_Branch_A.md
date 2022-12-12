## Title Element (via xip-to-bia-v4-a.xslt)

This is sourced from either `c:titleAlternate`, `tna:curatedTitle`
or `dc:title` elements in the XIP document.

| XPath Source Location                                                   | Preference |
|-------------------------------------------------------------------------|------------|
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:titleAlternate        | 1          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:curatedTitle | 2          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:title         | 3          |

It is important to mention, that if the `dc:title` element is not
present, then no `Title` element will be created at all - even
if a `c:titleAlternate` or `tna:curatedTitle` element also exists within
the Deliverable Unit.

