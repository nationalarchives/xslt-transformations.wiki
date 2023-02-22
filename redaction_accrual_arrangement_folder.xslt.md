# redaction_accrual_arrangement_folder.xslt

This document covers the `redaction_accrual_arrangement_folder.xslt`, how it works
from a high level as well as more detailed information.

**Document Status: ** This page is a work in progress

## High Level View

* This XSLT is able to Move files on disk from one directory to another
* This XSLT makes minor changes to XIP documents, reflecting the moved files

## Transform Info

| Name            | Value              |
|-----------------|--------------------|
| Type            | Identity Transform |
| Input Document  | XIP Document       |
| Result Document | XIP Document       |
| Parameters      | 2 Parameters       |

## 1. Changes to the XIP document, made by the XSLT

The XSLT has the potential to update
all values across 2 XPaths, namely

* `/XIP/Files/File/WorkingPath`
* `/XIP/DeliverableUnits/Manifestation/ManifestationFile/Path`

### ManifestationFile Path

Any `Manifestation` which has a
`DeliverableUnitRef` ending with a `_$NUMBER`,
i.e. "`987bf7ed-69e0-4058-ac59-b307ac3bb838_2`"
will have it's `ManifestationFile/Path` updated
to have the same `Path` as the **original**,
which can be found in another `Manifestation`
which shares the same `DeliverableUnitRef` UUID,
but doesn't end with a `_$NUMBER`.

Consider the following Sample `DeliverableUnits` XML Snippet from a `XIP`
XML document, where the first `Manifestation` is Updated by the XSLT.

```XML
<DeliverableUnits xmlns="http://www.tessella.com/XIP/v4">

  <!-- This Manifestation will have it's ManifestationFile Path
       Updated, because it's DeliverableUnitRef
       ends with "_$NUMBER" -->  
  <Manifestation>
    <DeliverableUnitRef>987bf7ed-69e0-4058-ac59-b307ac3bb838_2</DeliverableUnitRef> <!-- Ends in _$NUMBER -->
    <ManifestationFile>
      <!-- Following Path will be UPDATED to /path/to/original-file.txt -->
      <Path>/different/path/to/another-file.txt</Path>
    </ManifestationFile>
  </Manifestation>

  <!-- This Manifestation does not get updated, because
       DeliverableUnitRef does not end with _$NUMBER -->
  <Manifestation>
    <DeliverableUnitRef>987bf7ed-69e0-4058-ac59-b307ac3bb838</DeliverableUnitRef>
    <ManifestationFile>
      <!-- Updated Path above is taken from this Path -->
      <Path>/path/to/original-file.txt</Path>
    </ManifestationFile>
  </Manifestation>

</DeliverableUnits>
```

### File WorkingPath

1. The XSLT updates the `/XIP/Files/File/WorkingPath` value
2. The XSLT "Moves a file" on the computer which is running the XSLT

```XML
<Files>
  <File>
    <FileRef>6779ff71-46ab-486a-a47b-1f8d22de0402</FileRef>
    <FileName>Record1_R2.pdf</FileName>
    <WorkingPath>RED 1</WorkingPath>
  </File>
</Files>
```

## 2. External File movements, executed by the XSLT

**TECHNICAL NOTE:** The XSLT makes use of a
custom TNA Java/Scala function
called "move-file" which must be
included in the JVMs Classpath at runtime.