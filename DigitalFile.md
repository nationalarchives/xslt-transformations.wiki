## DigitalFile Element

A `DigitalFile` element is mapped from an input XIP `File` element.

&lt;DigitalFile&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileName /&gt;](#digitalfilename)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileRef /&gt;](#digitalfileref)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFilePartNumber /&gt;](#digitalfilepartnumber)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileSize /&gt;](#digitalfilesize)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileNumberOfPages /&gt;](#digitalfilenumberofpages)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileFormat /&gt;](#digitalfileformat)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFilePUID /&gt;](#digitalfilepuid)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileServerLocation /&gt;](#digitalfileserverlocation)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileDirectory /&gt;](#digitalfiledirectory)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureType /&gt;](#closuretype)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureCode /&gt;](#closurecode)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RecordOpeningDate /&gt;](#recordopeningdate)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureStatus /&gt;](#closurestatus)<br/>
&lt;/DigitalFile&gt;<br/>


### DigitalFileName

The `DigitalFileName` element, is preferably sourced from the [Associated Deliverable Unit](Replica#associated-deliverable-unit)'s
`tna:curatedTitle` value. Failing that, the XSLT will look source the value from the `File`'s `FileName` element.

| XPath                                                                                                                   | Preference   |
|-------------------------------------------------------------------------------------------------------------------------|--------------|
| `$DeliverableUnit`/Metadata/tna:metadata/rdf:RDF/tna:BornDigitalRecord/tna:cataloguing/tna:Cataloguing/tna:curatedTitle | 1            |
| File/FileName                                                                                                           | 2            |

When the `tna:curatedTitle` element is found and used,
the value in `File/FileName` is placed in an `originalName` attribute.

So, if the `tna:curatedTitle` was "A curated title" and
`File/FileName` was "Title within File", that would produce 

```XML
<DigitalFileName originalName="Title within File">A curated title</DigitalFileName> 
```

### DigitalFileRef

The XSLT looks for the presence of a `tna:discoveryFileId` value first,
if that's not available, it will use the value in the `FileRef` element.

| XPath                                                                                                    | Preference   |
|----------------------------------------------------------------------------------------------------------|--------------|
| File/Metadata/tna:metadata/rdf:RDF/tna:DigitalRecord/tna:digitalFile/tna:DigitalFile/tna:discoveryFileId | 1            |
| File/FileRef                                                                                             | 2            |

### DigitalFilePartNumber

This is simply the Index Number of the `DigitalFile` which is being produced,
so if it's the first XML entry then this will be `1`, the second `2`, etc.

**IMPORTANT:**: Outputted `DigitalFile` elements are **SORTED** based on the
original `File/FileName`. Because of this, the new ORDER of the outputted
`DigitalFile` elements **may** be different to the order of the
`File` inputs which they are mapped from.

### DigitalFileSize

The value of the Source `File/FileSize` divided by 1024.

Only an integer with no decimal places will be produced by the XSLT.

In the XML Schema, there is an Annotation for `DigitalFileSize`, stating:

`defines file size in KB`

### DigitalFileNumberOfPages

The total number of Source `File` elements which are being mapped into
`DigitalFile` elements. Will be repeated for each `DigitalFile` element.

### DigitalFileFormat

The XSLT attempts to open and perform a look-up inside the [Droid Signature File](xip-to-bia-v4-a.xslt#parameters) XML file. This was passed as a URI reference in the global XSLT parameter [droid-signature-file](xip-to-bia-v4-a.xslt#parameters).

```XPath
/sf:FFSignatureFile/sf:FileFormatCollection/sf:FileFormat[@PUID = $puid]/@MIMEType
```

The namespace sf in the above XPath is "`http://www.nationalarchives.gov.uk/pronom/SignatureFile`".

The XPath searches for a `MIMEType` Attribute on a `FileFormat` element,
where it's `PUID` Attribute is equal to `File/FormatInfo/FormatPUID`.

So, if the FormatPUID was `x-fmt/10` 

```XML
<File>
  <FormatInfo>
    <FormatPUID>x-fmt/10</FormatPUID>
  </FormatInfo>
</File>
```

It would get the MimeType `application/dbase` from the Signature DROID File.

```XML
<FileFormat ID="20" MIMEType="application/dbase"
            Name="dBASE Database" PUID="x-fmt/10"
            Version="IV">
  <InternalSignatureID>544</InternalSignatureID>
  <InternalSignatureID>545</InternalSignatureID>
  <InternalSignatureID>546</InternalSignatureID>
  <InternalSignatureID>547</InternalSignatureID>
  <InternalSignatureID>548</InternalSignatureID>
  <InternalSignatureID>549</InternalSignatureID>
  <InternalSignatureID>550</InternalSignatureID>
  <Extension>dbf</Extension>
</FileFormat>
```

### DigitalFilePUID

This is sourced directly from `File/FormatInfo/FormatPUID`.

### DigitalFileServerLocation

The XSLT currently, does not produce this Element.

### DigitalFileDirectory

The XSLT produces a `DigitalFileDirectory` element within
each `DigitalFile`, with a `completePath` attribute.

the `completePath` attribute is sourced directly from the
`File/WorkingPath` element.

`<WorkingPath>FCO 37/FS/92/P/026/105/FCO37-FSP026.105.92</WorkingPath>` =>
`<DigitalFileDirectory completePath="FCO 37/FS/92/P/026/105/FCO37-FSP026.105.92"/>`

#### Understanding WorkingPath and Path Segments

The Element `<WorkingPath>FCO 37/FS/92/P/026/105/FCO37-FSP026.105.92</WorkingPath>`
contains a Path consisting of 7 Path Segments, namely
"FCO 37", "FS", "92", "P", "026", "105" and "FCO37-FSP026.105.92"

The XSLT will create a child `Folder` element within
`DigitalFileDirectory` for each Path Segment.

**IMPORTANT:** The XSLT maps across the Path Segments in reverse order,
so if we take the `WorkingPath` example above, "FCO37-FSP026.105.92" will be
mapped to a `Folder` structure first, followed by "105", then "026" and so on.

#### Folder Elements

Each BIA `Folder` structure must include at least a `Label` and an `ID` element,
they optionally may include a `ParentId` element, see the following example: 

```XML
<Folder>
  <Label>ILB 2/Metropolitan Police Service reports</Label> <!-- Required -->
  <ID>b5044f81-e7e6-45c6-9bfc-02ba9bf1ee6a</ID> <!-- Required -->
  <ParentId>7db88a18-6e43-41e0-ada5-f402fd3e37da</ParentId> <!-- Optional -->
</Folder>
```

Precisely how each Path Segment is mapped to an Output `Folder` structure
is mostly influenced by a `Directory` Element found in the
external [Directories](xip-to-bia-v4-a.xslt#parameters)
XML File ([see sample below](#sample-directories-XML-file)),
which is set as a [Global XSLT Parameter](xip-to-bia-v4-a.xslt#parameters).

#### Choosing the "Directory" Element to Map to a Folder Structure

For a given Path Segment which the XSLT is processing, it looks up a
`Directory` element in the Directories XML file by matching a `Directory/Label`
to the "Current Path" of the Path Segment that's currently being processed.

As an example, let's say the `WorkingPath` was "WO 95/16/2" (3 Path Segments)
and we were currently processing the 2nd Segment "16", the "Current Path"
of this Segment would be "WO 95/16".

The XSLT would attempt to look for a `Directory` element in the Directories
XML File with a `Label` equal to "WO 95/16".

#### The Label Element of a Folder

Once the `Directory` to map from has been chosen, the output `Label` element
will be sourced from the `AlternateLabel` or `CuratedLabel` within the
`Directory` element, if neither of them are found, or if a `Directory`
element is not found matching the "Current Path",
then the `Label` will simply be the name of the Path Segment we are
currently processing, e.g. "16".

| XPath (Within Directories XML)       | Preference |
|--------------------------------------|------------|
| `$Directory`/AlternateLabel          | 1          |
| `$Directory`/CuratedLabel            | 2          |
| The "Path Segment" we are processing | 3          |

#### The ID Element of a Folder

Once the `Directory` to map from has been chosen, the output `ID` element
is sourced directly from the `Directory` element's `ID` child.

If no `Directory` was found for the "Current Path" then the XSLT will
produce a blank `<ID />` element.

#### The ParentID of a Folder

Once the `Directory` to map from has been chosen, if the `Directory`
element contains a `ParentID` element, then this value will be mapped directly
through to the output `Folder`.

If the chosen `Directory` does not include a `ParentID` element, or
if no `Directory` element was found for the "Current Path", then
no `ParentID` element will be produced in the `Folder` structure.

### ClosureType

The `ClosureType` element is sourced directly from the [Associated Deliverable Unit](Replica#associated-deliverable-unit)'s
`c:closureType` value. This is the same logic/code for
as [ClosureType](InformationAsset_ClosureType_Branch_A) in `InformationAsset`.

```XPath
$DeliverableUnit/Metadata/tna:metadata/c:closure/c:closureType
```

### ClosureCode

The `ClosureCode` element is sourced directly from the [Associated Deliverable Unit](Replica#associated-deliverable-unit)'s
`c:closureCode` value. This is the same logic/code for
as [ClosureCode](InformationAsset_ClosureCode_Branch_A) in `InformationAsset`.

```XPath
$DeliverableUnit/Metadata/tna:metadata/c:closure/c:closureCode
```

### RecordOpeningDate

The `RecordOpeningDate` element is built in exactly the same way
as [RecordOpeningDate](InformationAsset_RecordOpeningDate_Branch_A) in
`InformationAsset`, except that the `DeliverableUnit` which we are 
pulling data from is the [Associated Deliverable Unit](Replica#associated-deliverable-unit) of
the `Manifestation` we are currently processing.

### ClosureStatus

The `ClosureStatus` element is built in exactly the same way
as [ClosureStatus](InformationAsset_ClosureStatus_Branch_A) in
`InformationAsset`, except that the `DeliverableUnit` which we are pulling
data from is the [Associated Deliverable Unit](Replica#associated-deliverable-unit) of
the `Manifestation` we are currently processing.

### Sample Directories XML file

```XML
<Directories xmlns="http://nationalarchives.gov.uk/dri/catalogue/api">
  <Directory>
    <Label>WO 95/16/2</Label>
    <ID>4a10c7e5-c653-4e91-a390-939103a0cf78</ID>
    <ParentID>7db88a18-6e43-41e0-ada5-f402fd3e37da</ParentID>
  </Directory>
  <Directory>
    <Label>ILB 2/Metropolitan Police Service reports</Label>
    <CuratedLabel>Better folder name</CuratedLabel>
    <AlternateLabel>Alternate label</AlternateLabel>
    <ID>7db88a18-6e43-41e0-ada5-f402fd3e37da</ID>
  </Directory>
  <!-- ... More Directory Elements ... -->
</Directories>
```
