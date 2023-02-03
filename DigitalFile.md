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

This element is never produced by the XSLT, but is included here for completeness 

### DigitalFileDirectory
### ClosureType
### ClosureCode
### RecordOpeningDate
### ClosureStatus
