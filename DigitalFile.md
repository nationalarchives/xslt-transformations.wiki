## DigitalFile Element

A `DigitalFile` element is mapped from an input XIP `File` element.

&lt;DigitalFile&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileName /&gt;](#digital-file-name)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileRef /&gt;](#digital-file-ref)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFilePartNumber /&gt;](#digital-file-part-number)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileSize /&gt;](#digital-file-size)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileNumberOfPages /&gt;](#digital-file-number-of-pages)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileFormat /&gt;](#digital-file-format)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFilePUID /&gt;](#digital-file-PUID)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileServerLocation /&gt;](#digital-file-server-location)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;DigitalFileDirectory /&gt;](#digital-file-directory)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureType /&gt;](#closure-type)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureCode /&gt;](#closure-code)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RecordOpeningDate /&gt;](#record-opening-date)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureStatus /&gt;](#closure-status)<br/>
&lt;/DigitalFile&gt;<br/>


### DigitalFileName

The `DigitalFileName` element, is preferably sourced from the Associated Deliverable Unit's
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

The XSLT will create a number of child `Folder` elements, within
`DigitalFileDirectory` for each Path Segment.

Precisely how each `Folder` section is written and how a Path Segment
maps to it can be affected by an
external [Directories](xip-to-bia-v4-a.xslt#parameters)
XML File, which is set as a
[Global XSLT Parameter](xip-to-bia-v4-a.xslt#parameters).

#### Folder Elements

The XSLT will produce 

The XSLT pays attention to the required
"[directories](xip-to-bia-v4-a.xslt#parameters)" Global Parameter.

If a `WorkingPath` value was "`My/Folder/Structure`", this would result in
3 `Folder` elements to be produced, each Folder element representing a Path
Segment, i.e. "`My`", "`Folder`" and "`Structure`".

```XML
<DigitalFileDirectory completePath="My/Folder/Structure">
  <Folder>
    <Label>Structure</Label>
    <ID/>
  </Folder>
  <Folder>
    <Label>Folder</Label>
    <ID/>
  </Folder>
  <Folder>
    <Label>My</Label>
    <ID/>
  </Folder>
</DigitalFileDirectory>
```

### ClosureType
### ClosureCode
### RecordOpeningDate
### ClosureStatus



### Sample Directories XML file

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Directories xmlns="http://nationalarchives.gov.uk/dri/catalogue/api">
  <Directory>
    <Label>WO 95/16/2</Label>
    <ID>4a10c7e5-c653-4e91-a390-939103a0cf78</ID>
    <ParentID>7db88a18-6e43-41e0-ada5-f402fd3e37da</ParentID>
  </Directory>
  <Directory>
    <Label>WO 95/39/2</Label>
    <ID>4c1d07cb-f26e-437f-b348-625a3c8006d4</ID>
    <ParentID>b5044f81-e7e6-45c6-9bfc-02ba9bf1ee6a</ParentID>
  </Directory>
  <!-- ... More Directory Elements ... -->
</Directories>
```
