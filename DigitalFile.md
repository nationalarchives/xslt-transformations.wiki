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


### DigitalFileNumberOfPages
### DigitalFileFormat
### DigitalFilePUID
### DigitalFileServerLocation
### DigitalFileDirectory
### ClosureType
### ClosureCode
### RecordOpeningDate
### ClosureStatus
