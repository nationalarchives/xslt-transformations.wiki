# redaction_accrual_arrangement_folder.xslt

This document covers the `redaction_accrual_arrangement_folder.xslt`, how it works
from a high level as well as more detailed information.

**Document Status:** This page is a work in progress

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

## XSLT Global Parameters

Neither parameters are **required** to be set by the XSLT, as both are given defaults.

| Name              | Type                                           | Description                                                              | 
|-------------------|------------------------------------------------|--------------------------------------------------------------------------|
| production        | Boolean (Default: "`true`")                    | If "true", the XSLT performs "File Move" operations, otherwise a dry-run | 
| content-base-path | String (Default: "`/home/ihoyle/arrangement`") | The XSLT uses this as a base directory to move files within              |


## 1. Changes to the XIP document, made by the XSLT

The XSLT has the potential to update
all values across 2 XPaths, namely

* `/XIP/Files/File/WorkingPath`
* `/XIP/DeliverableUnits/Manifestation/ManifestationFile/Path`

### Update 1 - ManifestationFile Path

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

### Update 2 - File WorkingPath (and Optionally File Move)

1. The XSLT updates the `/XIP/Files/File/WorkingPath` value
2. The XSLT "Moves a file" on the computer which is running the XSLT providing the [production](#xslt-global-parameters) parameter is set to "true".

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">
  <DeliverableUnits>
    <Manifestation>
      <ManifestationFile>
        <FileRef>6779ff71-46ab-486a-a47b-1f8d22de0402_1</FileRef>
      </ManifestationFile>
    </Manifestation>
  </DeliverableUnits>

  <Files>
    <File>
      <FileRef>6779ff71-46ab-486a-a47b-1f8d22de0402_1</FileRef>
      <FileName>Record1_R2.pdf</FileName>
      <WorkingPath>RED 1</WorkingPath>
    </File>
  </Files>

</XIP>
```

### Update Logic

There is some in-depth logic involved in navigating around
the XIP XML document and paths, to perform an Update to
the XML document and move a file on the local file system,
which is as follows:

1. The XSLT iterates through all `/XIP/File` element blocks.
   For all subsequent steps, our focus is on an
   Individual `File` element we are processing. 

2. Let's call the `FileRef` element value `$FileRef`.

3. Find a `/XIP/DeliverableUnits/Manifestation` element,
   which has a `ManifestationFile/FileRef` value equal
   to `$FileRef`, let's refer to this `Manifestation` 
   element as `$duManifestation`.
   
4. If `$duManifestation` (a `Manifestation` element)
   has a `DeliverableUnitRef` element which contains
   a "`_`" (e.g. "`6779ff71-46ab-486a-a47b-1f8d22de0402_1`",
   then we continue to step 5, otherwise there will
   be no update to this `File` block and no files
   will be moved on disk based on this `File` block.

5. Let us state that `$originalDuRef` is a Text
   String containing the Original (Non-Redacted) UUID 
   from `$duMaifestation/DeliverableUnitRef` (see step 4).
   i.e. if `$duMaifestation/DeliverableUnitRef` was
   "`6779ff71-46ab-486a-a47b-1f8d22de0402_1`" then
  `$originalDuRef` would be
   "`6779ff71-46ab-486a-a47b-1f8d22de0402`".

6. Look through all `/XIP/DeliverableUnits/Manifestation` elements,
   trying to find a particular `Manifestation` which has
   a `DeliverableUnitRef` value equal to `$originalDuRef`,
   let us call this `Manifestation` element `$originalManifestation`.

7. Inside the `$originalManifestation` (a `Manifestation`),
   let us call it's `ManifestationFile/FileRef` value
   `$originalFileRef`.

8. Look through all `/XIP/File` elements,
   trying to find a particular `File` which has a
   `FileRef` value equal to `$originalFileRef`.
   If we find a match, let's refer to the
   `WorkingPath` value within that matched `File`
   as `$originalWorkingPath`.

9. Providing the [production](#xslt-global-parameters) global
   XSLT parameter is set to "`true`", the XSLT will now
   attempt to move a single file from **"Move From Path"**
   to **"Move To Path"**. Exactly what these 2
   Paths are is detailed below in steps 10 and 11.

   Both of the two full paths are **prefixed** with the
   value found in the [content-base-path](#xslt-global-parameters)
   XSLT parameter, followed by "`/content/`".

10. Remembering that we are still processing a `File` element, 
    the full **"Move From Path"** will be:<br/>
    [content-base-path](#xslt-global-parameters) (_Global XSLT Parameter_) **+**<br/>
    `"/content/"` **+**<br/>
    `WorkingPath` (_from this_ `File`) **+**<br/>
    `"/"` **+**<br/>
    `FileName` (from this `File`)

11. Remembering that we are still processing a `File` element,
    the full **"Move To Path"** will be:<br/>
    [content-base-path](#xslt-global-parameters) (_Global XSLT Parameter_) **+**<br/>
    `"/content/"` **+**<br/>
    `$originalWorkingPath` (_see step 8_) **+**<br/>
    `"/"` **+**<br/>
    `FileName` (_from this_ `File`)

12. Finally, the `WorkingPath` of the `File` we are
    processing is updated to have
    the value `$originalWorkingPath` (_from step 8_),
    regardless of whether
    [content-base-path](#xslt-global-parameters) is
    set to "`true`" or not.
    
**TECHNICAL NOTE:** The XSLT makes use of a
custom TNA Java/Scala function
called "move-file" which must be
included in the JVMs Classpath at runtime.