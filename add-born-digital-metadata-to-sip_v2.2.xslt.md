# add-born-digital-metadata-to-sip_v2.2.xslt

This document covers the `add-born-digital-metadata-to-sip_v2.2.xslt`,
how it works from a high level as well as more detailed information.

**DOCUMENT STATUS:** This document is a WORK IN PROGRESS.

## High Level View

This transform takes an existing XIP document and enriches it with
additional Metadata, which includes Born Digital RDF Data.

New TNA "Metadata" elements are added into
some `DeliverableUnit` and `File` elements, at the locations:

```XPath
/XIP/DeliverableUnits/DeliverableUnit
/XIP/Files/File
```

TNA Metadata elements, when added, include RDF/XML content which
combine information from both the original source XIP document
along with the Metadata CSV/XML
File ([metadata-csv-xml-path](#global-xslt-parameters)).

## Transform Info

| Name            | Value                               |
|-----------------|-------------------------------------|
| Type            | Identity Transform                  | 
| Input Document  | XIP Document                        |
| Result Document | XIP Document                        |
| Parameters      | 5 Parameters (3 Required to be set) |

### Global XSLT Parameters

| Name                            | Description                                                                                                                                                                                                                                                                              | MANDATORY |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| redacted-manifestation-type     | An integer, default value is `100`,<br/>**TODO:** Further detail coming later                                                                                                                                                                                                            | NO        |
| presentation-manifestation-type | An integer, default value is `101`,<br/>**TODO:** Further detail coming later                                                                                                                                                                                                            | NO        |
| metadata-csv-xml-path           | Path to a Metadata CSV file, represented in XML format, see ["metadata-csv-xml-path" Sample XML Structure](#metadata-csv-xml-path-sample-xml-structure) for an example                                                                                                                   | YES       |
| cs-part-schemas-uri             | Path to a "Schemas" XML file, see ["cs-part-schemas-uri" Sample XML Structure](#cs-part-schemas-uri-sample-xml-structure) for an example.<br/><br/>**NOTE:** Perhaps Obsolete? Despite being a required parameter, this variable does not appear to be referenced anywhere for this XSLT | YES       |
| cs-series-uri                   | Path to a "Series" XML file, see ["cs-series-uri" Sample XML Structure](#cs-series-uri-sample-xml-structure) for an example.<br/><br/>**NOTE:** When creating a metadata and it's RDF/XML element, this is used for populating the Dublin Core Creator property, only.                   | YES       |

## Global Terms

### Part Id

The "Part Id", is taken from the
first `DeliverableUnit`'s Catalogue Reference, i.e.

```XPath
/XIP/DeliverableUnits/DeliverableUnit[1]/CatalogueReference
```

## Updating the DeliverableUnit

The following is logic regarding how the XSLT performs
and update/enhancement to each `DeliverableUnit`.

### Terms

#### Deliverable Unit Title Path

The XSLT creates a "**Deliverable Unit Title Path**", which is
a path showing where a `DeliverableUnit` sits and its relationship
to its Ancestors.

* The "Deliverable Unit Title Path" consists of multiple Path Segments
* Each Path Segment represents a `DeliverableUnit` (1:1).
* Each Path Segment is sourced from the `DeliverableUnit`'s `Title` value.
* The XSLT recursively finds other parent Path Segments via
  the `ParentRef` value of the current
  `DeliverableUnit`and attempts to find another `DeliverableUnit` with a
  `DeliverableUnitRef` equal to this "ParentRef".
* Path Segments are separated by spaces "` `"
* Path Segments are Encoded/Escaped for a URI.

**An Example**

* The Following XML Snippet below would produce a Full Path of "**A B C**"

```XML
<DeliverableUnits>
  <DeliverableUnit>
    <Title>B</Title>
    <DeliverableUnitRef>19465569-9886-46bd-bac0-5b51bcb7405d</DeliverableUnitRef>
    <ParentRef>3a6d2c3c-2bb8-417c-9e8e-f6bb61e5c703</ParentRef>
  </DeliverableUnit>
  <DeliverableUnit>
    <Title>C</Title>
    <DeliverableUnitRef>7ec583c9-2b45-4d84-ba40-9ff41659f1a8</DeliverableUnitRef>
    <ParentRef>19465569-9886-46bd-bac0-5b51bcb7405d</ParentRef>
  </DeliverableUnit>
  <DeliverableUnit>
    <Title>A</Title>
    <DeliverableUnitRef>3a6d2c3c-2bb8-417c-9e8e-f6bb61e5c703</DeliverableUnitRef>
  </DeliverableUnit>
</DeliverableUnits>
```

#### File Path

The "**File Path**" of a `DeliverableUnit` takes the
[Deliverable Unit Title Path](#deliverable-unit-title-path) and
separates all of it's Path Segments by a forward slash "/", so the example
above producing "**A B C**" would become "**A/B/C**"

#### DeliverableUnit - File or Folder?

The XSLT determines if a `DeliverableUnit` is a **File** or a **Folder** by
going through a step of steps, which are detailed below.

* If the `DeliverableUnit` does not contain a `ParentRef` element,
  then the `DeliverableUnit` is considered to be a **Folder**.
* Search through all `/XIP/Manifestation` elements which,
have a `DeliverableUnitRef` value equal to the
`DeliverableUnitRef` of this `DeliverableUnit`
  * If the **first** `Manifestation` element found **DOES
NOT** contain a `ManifestationFile` child element, then
the `DeliverableUnit` is considered to be a **Folder**
  * otherwise if the first `Manifestation` element found
**DOES** contain one or more `ManifestationFile` child elements,
then the `DeliverableUnit` is considered to be a **File**.

### CSV File Substitution Path

The "**CSV File Substitution Path**", is created by taking the
first `identifier` found within the Metadata CSV/XML
(i.e. from the first row) and combining it with
a portion of the [Part Id](#part-id).

The XSLT essentially tries to create the shortest filesystem path,
which only includes the first portion of the [Part Id](#part-id).

* Let's say the [Part Id](#part-id) was "NXYZ1Y19HS001/ITEM_55"
* And that the first `identifier` found in Metadata CSV/XML was "file:/work/NXYZ1Y19HS001/ITEM_55/content/"
* The "CSV File Substitution Path" would then be "file:/work/NXYZ1Y19HS001/"

#### CSV Row Identifier

The "**CSV Row Identifier**" combines
the [CSV File Substitution Path](#csv-file-substitution-path)
and the [File Path](#file-path) together, i.e.

[CSV File Substitution Path](#csv-file-substitution-path) **+** **"/"** **+** 
[File Path](#file-path)

Also, if the `DeliverableUnit` is
[considered to be a Folder](#deliverableunit-file-or-folder), the Path above
would be suffixed with an additional forward slash **"/"**.

### Selecting the CSV Row

The XSLT selects the "**CSV Row**" for the
`DeliverableUnit` by matching
the [CSV Row Identifier](#csv-row-identifier) text string
against a row's "**identifier**" value.

```XML
<rows>
  <row>
    <elem name="identifier">file:/path/FOLDER1Y19HS001/PACKAGE_1/content/dir1/d1f1.tif</elem>
    <elem name="checksum">c0411a20ba9129118c062e88d8de50b214d17d56</elem>
    <elem name="file_name_translation_language">welsh</elem>
   </row>
  <!-- ... more rows ... -->
</rows>
```

### Selecting Redacted CSV Row(s)

The XSLT may select numerous "**Redacted CSV Row**"(s) for
the `DeliverableUnit`.

It does this by matching the
[CSV Row Identifier](#csv-row-identifier) text string
against either:

1. A row's "**original_identifier**" value, OR failing that --
2. A row's "**retained_record_identifier**" value

There could be 0, 1 or more **Redacted CSV Row**s for a given
[CSV Row Identifier](#csv-row-identifier).

### The UnRedacted version identifier "String"

The XSLT finds an "**Unredacted Version Identifier**"
(Original) by navigating to the
selected [CSV Row](#selecting-the-csv-row)
and selecting either:

1. The "**original_identifier**" value from the row if it has content, or failing that
2. The "**retained_record_identifier**" value from the row

## Update Logic

### XIP Root Element Update

The XSLT **adds** the following namespaces to the root `XIP` element.

| prefix  | namespace                                    |
|---------|----------------------------------------------|
| dcterms | http://purl.org/dc/terms/                    |
| rdf     | http://www.w3.org/1999/02/22-rdf-syntax-ns#  |
| rdfs    | http://www.w3.org/2000/01/rdf-schema#        |
| tna     | http://nationalarchives.gov.uk/metadata/tna# |
| xs      | http://www.w3.org/2001/XMLSchema             |

### Deleting DeliverableUnits

The XSLT **can delete** `DeliverableUnit` elements.

1. The XSLT attempts to find
   an [Unredacted version identifier string](#the-unredacted-version-identifier-string)
2. The XSLT then searches for any other CSV row which
   has an "**identifier**" value equal to
   this [identifier string](#the-unredacted-version-identifier-string)
3. If the XSLT **does** find a matching CSV row, it will
   delete the `DeliverableUnit` element we are processing
   and the `DeliverableUnit` will not be produced in the result.

### Adding Metadata to the DeliverableUnit

The XSLT adds a `Metadata` element to the `DeliverableUnit`,
assuming that no `Metadata` element existed there before.

The XSLT will also only add a `Metadata` elements
to the `DeliverableUnit`'s in the Content Folder
only, or put another way, only `DeliverableUnit`'s
which have a [File Path](#file-path)
which include "/content" and without the `CatalogueReference`.

Some valid examples, for reference:

```
TEST_1/content/dir1
TEST_1/content
TEST_1/content/dir2/d2f1.tif
TEST_1/content/dir2/d2f2.mp4
```

**Note**: The "ead" namespace is hardcoded to "urn:isbn:1-931666-22-9".

```XML
<Metadata xmlns="http://www.tessella.com/XIP/v4"
          schemaURI="http://nationalarchives.gov.uk/metadata/tna#">

  <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#"
                xmlns:dcterms="http://purl.org/dc/terms/"
                xmlns:ead="urn:isbn:1-931666-22-9"
                xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
      <!-- Either tna:BornDigitalRecord or tna:DigitalFolder -->
    </rdf:RDF>
  </tna:metadata>

</Metadata>
```

The XSLT creates a
`tna:BornDigitalRecord` or `tna:DigitalFolder` 
element within the `rdf:RDF` depending on whether
the `DeliverableUnit` is considered to
be a [File](#metadata-when-the-deliverableUnit-is-a-file)
or a [Folder](#metadata-when-the-deliverableUnit-is-a-folder).

Other than the difference of the containing element,
the actual RDF content inserted within that appears
to be largely the same regardless of whether the
`DeliverableUnit` is a File or a Folder.

#### Metadata when the DeliverableUnit is a Folder

When the `DeliverableUnit` is considered to
be a [Folder](#deliverableunit-file-or-folder),
the XSLT will populate RDF metadata within
a `tna:DigitalFolder`.

```XML
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
  <tna:DigitalFolder>
    <!-- metadata fields -->
  </tna:DigitalFolder>
</rdf:RDF>
```

#### Metadata when the DeliverableUnit is a File

When the `DeliverableUnit` is considered to
be a [File](#deliverableunit-file-or-folder),
the XSLT will populate RDF metadata within
a `tna:BornDigitalRecord`.

```XML
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#">
  <tna:BornDigitalRecord>
    <!-- metadata fields -->
  </tna:BornDigitalRecord>
</rdf:RDF>
```

#### Writing the cataloguing content

Whether the XSLT is writing to a
`tna:BornDigitalRecord` or a `tna:DigitalFolder`,
the process of writing `tna:cataloguing` is the same.

The XSLT will produce a `tna:cataloguing` element
child inside the parent `tna:BornDigitalRecord` or
`tna:DigitalFolder` element and then also
create a `tna:Cataloguing` element inside that, i.e.

```XML
<tna:BornDigitalRecord>
  <tna:cataloguing>
    <tna:Cataloguing>
      <!-- RDF/XML content -->
    </tna:Cataloguing>
  </tna:cataloguing>
</tna:BornDigitalRecord>
```

The XSLT will then produce a number of RDF/XML
triples, pulling in some data from the original XIP
document and some
from the [Selected CSV Row](#selecting-the-csv-row)

| RDF/XML Output Field                      | Source (Area)                              | Source (Detail)                                                                                                                                                                                                                                                                                    | Alterations                                                                                                                                                              |
|-------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| tna:collectionIdentifier                  | XIP                                        | /XIP/Collections/Collection/CollectionCode                                                                                                                                                                                                                                                         | None                                                                                                                                                                     | 
| tna:batchIdentifier                       | DeliverableUnit                            | CatalogueReference                                                                                                                                                                                                                                                                                 | Strips everything after the first "/",<br/>so "a/b/c/d" becomes into "a".                                                                                                |
| tna:departmentIdentifier                  | DeliverableUnit                            | CatalogueReference                                                                                                                                                                                                                                                                                 | 1. Strips everything before first "/", so "a/b_suffix/c/d" becomes "b_suffix/c/d"<br/>2. Strips everything after the first "_", So "b_suffix/c/d" becomes "b".           |
| tna:seriesIdentifier                      | DeliverableUnit                            | CatalogueReference                                                                                                                                                                                                                                                                                 | 1. Strips everything before first "/", so "a/b_suffix/c/d" becomes "b_suffix/c/d"<br/>2. Strips everything before the first "_", So "b_suffix/c/d" becomes "suffix/c/d". |
| tna:iaid                                  | [Selected CSV Row](#selecting-the-csv-row) | "iaid" column                                                                                                                                                                                                                                                                                      | None                                                                                                                                                                     |
| tna:parentIdentifier                      | DeliverableUnit                            | ParentRef                                                                                                                                                                                                                                                                                          | None                                                                                                                                                                     |
| dcterms:title (Tag 1)                     | [Selected CSV Row](#selecting-the-csv-row) | Preferably "file_name" column or if that's empty, "title" column.<br/>Additionally an `@xml:lang` attribute will be added, sourced from the "file_name_language" column, if it exists.                                                                                                             | None                                                                                                                                                                     |
| dcterms:title (Tag 2)                     | [Selected CSV Row](#selecting-the-csv-row) | "file_name_translation" column. <br/>Additionally an `@xml:lang` attribute will be added, sourced from the "file_name_translation_language" column, if it exists.                                                                                                                                  | None                                                                                                                                                                     |
| dcterms:description                       | [Selected CSV Row](#selecting-the-csv-row) | "description" column                                                                                                                                                                                                                                                                               | None                                                                                                                                                                     |
| dcterms:creator                           | [Series XML File](#global-xslt-parameters) | creatingBody inside a [Series XML File](#global-xslt-parameters).<br/>**IMPORTANT**: The exact [Series XML File](#global-xslt-parameters) chosen can be dynamically selected on a `DeliverableUnit` by `DeliverableUnit` basis, see [dcterms:creator Source Detail](#dctermscreator-source-detail) | None                                                                                                                                                                     |
| dcterms:coverage                          | [Series XML File](#global-xslt-parameters) | See [dcterms:coverage Source Detail](#dctermscoverage-source-detail)                                                                                                                                                                                                                               | See [dcterms:coverage Source Detail](#dctermscoverage-source-detail)                                                                                                     |
| tna:curatedTitle                          | [Selected CSV Row](#selecting-the-csv-row) | "curated_title" column                                                                                                                                                                                                                                                                             | None                                                                                                                                                                     |
| tna:physicalCondition                     | [Selected CSV Row](#selecting-the-csv-row) | "physical_condition" column                                                                                                                                                                                                                                                                        | None                                                                                                                                                                     |
| tna:internalGovernmentDepartment          | [Selected CSV Row](#selecting-the-csv-row) | "department" column                                                                                                                                                                                                                                                                                | None                                                                                                                                                                     |
| tna:formerReferenceDepartment (Tag 1)     | [Selected CSV Row](#selecting-the-csv-row) | "former_reference_department" column                                                                                                                                                                                                                                                               | None                                                                                                                                                                     |
| tna:formerReferenceDepartment (Tag 2)     | [Selected CSV Row](#selecting-the-csv-row) | "former_ref_department" column                                                                                                                                                                                                                                                                     | None                                                                                                                                                                     |
| tna:formerReferenceTNA                    | [Selected CSV Row](#selecting-the-csv-row) | "former_reference_TNA" column                                                                                                                                                                                                                                                                      | None                                                                                                                                                                     |
| tna:archivistNote                         | [Selected CSV Row](#selecting-the-csv-row) | See [tna:archivistNote Source Detail](#tnaarchivistnote-source-detail)                                                                                                                                                                                                                             | None                                                                                                                                                                     |
| dcterms:language                          | [Selected CSV Row](#selecting-the-csv-row) | "language" column                                                                                                                                                                                                                                                                                  | None                                                                                                                                                                     |
| dcterms:rights                            | [Selected CSV Row](#selecting-the-csv-row) | See [dcterms:rights Source Detail](#dctermsrights-source-detail)                                                                                                                                                                                                                                   | Produces a RDF resource. See [dcterms:rights Source Detail](#dctermsrights-source-detail)                                                                                |
| tna:legalStatus                           | [Selected CSV Row](#selecting-the-csv-row) | "legal_status" column                                                                                                                                                                                                                                                                              | Produces a RDF resource. See [tna:legalStatus Source Detail](#tnalegalstatus-source-detail)                                                                              |
| tna:heldBy                                | [Selected CSV Row](#selecting-the-csv-row) | "held_by" column                                                                                                                                                                                                                                                                                   | If the "held_by" column is empty, the XSLT will hardcode the value to "The National Archives, Kew"                                                                       |
| tna:note                                  | [Selected CSV Row](#selecting-the-csv-row) | "note" column                                                                                                                                                                                                                                                                                      | None                                                                                                                                                                     |
| tna:administrativeBackground              | [Selected CSV Row](#selecting-the-csv-row) | "administrative_background" column                                                                                                                                                                                                                                                                 | None                                                                                                                                                                     |
| tna:originalFormat                        | [Selected CSV Row](#selecting-the-csv-row) | "original_format" column                                                                                                                                                                                                                                                                           | None                                                                                                                                                                     |
| tna:VideoOrAudioLengthInHoursMinsAndSecs  | [Selected CSV Row](#selecting-the-csv-row) | "video_or_audio_length_in_hours_mins_and_secs" column                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:UsedFootageDurationInHoursMinsAndSecs | [Selected CSV Row](#selecting-the-csv-row) | "used_footage_duration_in_hours_mins_and_secs" column                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:relatedMaterial                       | [Selected CSV Row](#selecting-the-csv-row) | "related_material"                                                                                                                                                                                                                                                                                 | None                                                                                                                                                                     |
| tna:session                               | [Selected CSV Row](#selecting-the-csv-row) | "session" column                                                                                                                                                                                                                                                                                   | None                                                                                                                                                                     |
| tna:session_date                          | [Selected CSV Row](#selecting-the-csv-row) | "session_date" column                                                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:hearing_date                          | [Selected CSV Row](#selecting-the-csv-row) | "hearing_date" column                                                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:witness_list_1                        | [Selected CSV Row](#selecting-the-csv-row) | "witness_list_1" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:subject_role_1                        | [Selected CSV Row](#selecting-the-csv-row) | "subject_role_1" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:witness_list_2                        | [Selected CSV Row](#selecting-the-csv-row) | "witness_list_2" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:subject_role_2                        | [Selected CSV Row](#selecting-the-csv-row) | "subject_role_2" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:witness_list_3                        | [Selected CSV Row](#selecting-the-csv-row) | "witness_list_3" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:subject_role_3                        | [Selected CSV Row](#selecting-the-csv-row) | "subject_role_3" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:webArchiveUrl                         | [Selected CSV Row](#selecting-the-csv-row) | "web_archive_url" column                                                                                                                                                                                                                                                                           | None                                                                                                                                                                     |
| tna:category                              | [Selected CSV Row](#selecting-the-csv-row) | "category" column                                                                                                                                                                                                                                                                                  | None                                                                                                                                                                     |
| tna:classification                        | [Selected CSV Row](#selecting-the-csv-row) | "classification" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:corporateBody                         | [Selected CSV Row](#selecting-the-csv-row) | "corporate_body" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:curatedDate                           | [Selected CSV Row](#selecting-the-csv-row) | "curated_date" column                                                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:curatedDateNote                       | [Selected CSV Row](#selecting-the-csv-row) | "curated_date_note" column                                                                                                                                                                                                                                                                         | None                                                                                                                                                                     |
| tna:durationMins                          | [Selected CSV Row](#selecting-the-csv-row) | "duration_mins" column                                                                                                                                                                                                                                                                             | None                                                                                                                                                                     |
| tna:filmMaker                             | [Selected CSV Row](#selecting-the-csv-row) | "film_maker" column                                                                                                                                                                                                                                                                                | None                                                                                                                                                                     |
| tna:filmName                              | [Selected CSV Row](#selecting-the-csv-row) | "film_name" column                                                                                                                                                                                                                                                                                 | None                                                                                                                                                                     |
| tna:internalDepartment                    | [Selected CSV Row](#selecting-the-csv-row) | "internal_department" column                                                                                                                                                                                                                                                                       | None                                                                                                                                                                     |
| tna:originalIdentifier                    | [Selected CSV Row](#selecting-the-csv-row) | "original_identifier" column                                                                                                                                                                                                                                                                       | None                                                                                                                                                                     |
| tna:photographer                          | [Selected CSV Row](#selecting-the-csv-row) | "photographer" column                                                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:summary                               | [Selected CSV Row](#selecting-the-csv-row) | "summary" column                                                                                                                                                                                                                                                                                   | None                                                                                                                                                                     |
| tna:attachmentFormerReference             | [Selected CSV Row](#selecting-the-csv-row) | "attachment_former_reference" column                                                                                                                                                                                                                                                               | None                                                                                                                                                                     |
| tna:attachmentLink                        | [Selected CSV Row](#selecting-the-csv-row) | "attachment_link" column                                                                                                                                                                                                                                                                           | None                                                                                                                                                                     |
| tna:evidenceProvidedBy                    | [Selected CSV Row](#selecting-the-csv-row) | "evidence_provided_by" column                                                                                                                                                                                                                                                                      | None                                                                                                                                                                     |
| tna:contentManagementSystemContainer      | [Selected CSV Row](#selecting-the-csv-row) | "Content_management_system_container" column                                                                                                                                                                                                                                                       | None                                                                                                                                                                     |
| tna:businessArea                          | [Selected CSV Row](#selecting-the-csv-row) | "Business_area" column                                                                                                                                                                                                                                                                             | None                                                                                                                                                                     |
| tna:distressingContent                    | [Selected CSV Row](#selecting-the-csv-row) | "distressing_content" column                                                                                                                                                                                                                                                                       | None                                                                                                                                                                     |
| tna:dateCreated                           | [Selected CSV Row](#selecting-the-csv-row) | "date_created" column                                                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:separatedMaterial                     | [Selected CSV Row](#selecting-the-csv-row) | "separated_material" column                                                                                                                                                                                                                                                                        | None                                                                                                                                                                     |
| tna:tdrConsignmentRef                     | [Selected CSV Row](#selecting-the-csv-row) | "TDR_consignment_ref" column                                                                                                                                                                                                                                                                       | None                                                                                                                                                                     |
| tna:judgmentCourt                         | [Selected CSV Row](#selecting-the-csv-row) | "judgment_court" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |
| tna:judgmentDate                          | [Selected CSV Row](#selecting-the-csv-row) | "judgment_date" column                                                                                                                                                                                                                                                                             | None                                                                                                                                                                     |
| tna:judgmentName                          | [Selected CSV Row](#selecting-the-csv-row) | "judgment_name" column                                                                                                                                                                                                                                                                             | None                                                                                                                                                                     |
| tna:judgmentNeutralCitation               | [Selected CSV Row](#selecting-the-csv-row) | "judgment_neutral_citation" column                                                                                                                                                                                                                                                                 | None                                                                                                                                                                     |
| tna:checksumMd5                           | [Selected CSV Row](#selecting-the-csv-row) | "checksum_md5" column                                                                                                                                                                                                                                                                              | None                                                                                                                                                                     |
| tna:googleId                              | [Selected CSV Row](#selecting-the-csv-row) | "google_id" column                                                                                                                                                                                                                                                                                 | None                                                                                                                                                                     |
| tna:googleParentId                        | [Selected CSV Row](#selecting-the-csv-row) | "google_parent_id" column                                                                                                                                                                                                                                                                          | None                                                                                                                                                                     |
| tna:otherFormatVersionIdentifier          | [Selected CSV Row](#selecting-the-csv-row) | "other_format_version_identifier" column                                                                                                                                                                                                                                                           | None                                                                                                                                                                     |
| tna:parentDriRef                          | [Selected CSV Row](#selecting-the-csv-row) | "parent_dri_ref" column                                                                                                                                                                                                                                                                            | None                                                                                                                                                                     |

* **TODO:** "selects" (case_id, case_name, case_summary_id, etc)

##### dcterms:creator Source Detail

If the [cs-series-uri](#global-xslt-parameters) global 
XSLT parameter (_A path to a Series XML file_) contains
the string "`{part-id}`", this will be dynamically replaced
with the "Part ID" found in the `CatalogueReference` 
of the `DeliverableUnit` we are processing.

The "Part ID" of the CatalogueReference here is found
by stripping all content prior to the first "/" seen.

* If the [cs-series-uri](#global-xslt-parameters)
was "`/my/path/to/{part-id}/series.xml`"
* And the `DeliverableUnit/CatalogueReference` value was "`PREFIX/ITEM_729`"
* Then the exact Series XML file selected for this
  `DeliverableUnit` would be found at "/my/path/to/**ITEM_729**/series.xml"
* The XSLT would then pull the value from the `creatingBody`
  element within this Series XML file for the `dcterms:creator` element.

If the [cs-series-uri](#global-xslt-parameters) parameter does NOT
contain a "`{part-id}`" string, then the Series XML file will not
be dynamic on a DeliverableUnit by DeliverableUnit basis and will
always feed from the same Series XML file.

##### dcterms:coverage Source Detail

The `dcterms:coverage` element will contain either:

1. A `tna:CoveringDates` element, with `tna:startDate` and
   `tna:endDate` child elements, Or
2. A `tna:dateRange` element.

###### tna:CoveringDates

```XML
<dcterms:coverage>
  <tna:CoveringDates>
    <tna:startDate>2001-01-01</tna:startDate> <!-- CSV source_date = 2001-01-01 --> 
    <tna:endDate>2014-05-22</tna:endDate> <!-- CSV end_date = 2014-05-22 -->
  </tna:CoveringDates>
</dcterms:coverage>
```

* If the "start_date" **and** "end_date" columns are present
  in the [Selected CSV Row](#selecting-the-csv-row), the XSLT
  produce both `tna:startDate` and `tna:endDate` child elements,
  pulling the respective values through from the CSV file.
* If the "start_date" column does not exist in 
  the [Selected CSV Row](#selecting-the-csv-row), but an
  "end_date" column does have a value, both
  `tna:startDate` and `tna:endDate` elements will be produced
  but will both have the same value, taken from the "end_date" column.
  
###### tna:dateRange

```XML
<dcterms:coverage>
  <!-- text pulled directly through, unaltered -->
  <tna:dateRange>2001-01-01 - 2002-01-01</tna:dateRange>
</dcterms:coverage>
```

* If the "date_range" column is present and has a value in
  the [Selected CSV Row](#selecting-the-csv-row), the XSLT
  will produce a `tna:dateRange` child element,
  pulling the value directly through from the CSV file.

###### The possibility of both

If both ("start_date" / "end_date") columns exist
within the [Selected CSV Row](#selecting-the-csv-row)
**as-well as** the "date_range" column, then two
`dcterms:coverage` elements will be produced, one containing
a `tna:CoveringDates` element and the other containing a
`tna:dateRange`.

##### dcterms:rights Source Detail

The XSLT can produce numerous `dcterms:rights` property URIs, e.g.

```XML
<dcterms:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Crown_copyright"/>
```

* The XSLT takes the "rights_copyright" column value
from the [Selected CSV Row](#selecting-the-csv-row) and
then separates them into individual "rights items" by a comma ",".
* For each of these "rights items" then has spaces replaced by an
  underscore "_" and appended to a DataGOV resource root.

So, if the "rights_copyright" value was
"hello,world,Apple corp,pear,Acme Company LTD", this would create the
following XML snippet:

```XML
<dcterms:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/hello"/>
<dcterms:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/world"/>
<dcterms:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Apple_corp"/>
<dcterms:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/pear"/>
<dcterms:rights rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Acme_Company_LTD"/>
```

_NOTE:_ One caveat, is if the XSLT comes across a "rights_copyright" item
        "crown copyright" (regardless how the case appears), this will be
        translated to `http://datagov.nationalarchives.gov.uk/resource/Crown_copyright`

##### tna:archivistNote Source Detail

Providing the "archivist_note" column exists and contains some content,
the `tna:archivistNote` element will be produced.

The `tna:archivistNote` element contains a child `tna:ArchivistNote`
element (_Notice capital A_) and within that a
`tna:archivistNoteInfo` element is produced, with content sourced directly
from the "archivist_note" column from the
[Selected CSV Row](#selecting-the-csv-row).

Also, the XSLT will produce a `tna:archivistNoteDate` element
if it sees the "date_archivist_note" column exists and contains some content.

###### Sample Input/Output

| archivist_note          | date_archivist_note |
|-------------------------|---------------------|
| A sample Archivist Note | 2001-01-01          |

```XML
<tna:archivistNote>
  <tna:ArchivistNote>
    <tna:archivistNoteInfo>A sample Archivist Note</tna:archivistNoteInfo>
    <tna:archivistNoteDate>2001-01-01</tna:archivistNoteDate>
  </tna:ArchivistNote>
</tna:archivistNote>
```

##### tna:legalStatus Source Detail

The XSLT uses the "legal_status" column value
from the [Selected CSV Row](#selecting-the-csv-row).

The XSLT Maps a Source Value to a RDF resource URI, see the table below.

| Source (**Ignore Case**) | Result URI value                                                       |
|--------------------------|------------------------------------------------------------------------|
| public record            | http://datagov.nationalarchives.gov.uk/resource/Public_Record          |
| public records           | http://datagov.nationalarchives.gov.uk/resource/Public_Records         |
| public record(s)         | http://datagov.nationalarchives.gov.uk/resource/Public_Record(s)       |
| not public record        | http://datagov.nationalarchives.gov.uk/resource/Not_Public_Record      |
| not public record(s)     | http://datagov.nationalarchives.gov.uk/resource/Not_Public_Record(s)   |
| welsh public record      | http://datagov.nationalarchives.gov.uk/resource/Welsh_Public_Record    |
| welsh public records     | http://datagov.nationalarchives.gov.uk/resource/Welsh_Public_Records   |
| welsh public record(s)   | http://datagov.nationalarchives.gov.uk/resource/Welsh_Public_Record(s) |

###### Example

If the "**legal_status**" value was "**Public Record(s)**", the XSLT would produce the XML:

```XML
<tna:legalStatus rdf:resource="http://datagov.nationalarchives.gov.uk/resource/Public_Record(s)" />
```

#### Writing the digital file content

Whether the XSLT is writing to a
`tna:BornDigitalRecord` or a `tna:DigitalFolder`,
the process of writing `tna:digitalFile` is the same.

The XSLT will produce a `tna:digitalFile` element
child inside the parent `tna:BornDigitalRecord` or
`tna:DigitalFolder` element and then also
create a `tna:DigitalFile` element inside that, i.e.

```XML
<tna:BornDigitalRecord>
  <tna:digitalFile>
    <tna:DigitalFile>
      <!-- RDF/XML content -->
    </tna:DigitalFile>
  </tna:digitalFile>
</tna:BornDigitalRecord>
```

The XSLT will then produce a number of RDF/XML
triples, pulling in some data from the
original XIP, document and some
from the [Selected CSV Row](#selecting-the-csv-row).

| RDF/XML Output Field                 | Source (Area)                                    | Source (Detail)                                                                                              | Alterations                                                 |
|--------------------------------------|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| dcterms:modified (Tag 1)             | [Selected CSV Row](#selecting-the-csv-row)       | "date_last_modified" column                                                                                  | None                                                        | 
| dcterms:modified (Tag 2)             | [Selected CSV Row](#selecting-the-csv-row)       | "last_modified_date" column                                                                                  | None                                                        |
| tna:fileIdentifier                   | File                                             | FileRef                                                                                                      | None                                                        |
| tna:filePathAndName                  | DeliverableUnit                                  | see [File Path](#File Path)                                                                                  | Value comes from `DeliverableUnit`' [File Path](#File Path) |
| tna:hasRedactedFile                  | [Redacted CSV Row](#selecting-redacted-csv-rows) | see [tna:hasRedactedFile Source Detail](#tnahasredactedfile-source-detail)                                   |                                                             |
| tna:hasPresentationManifestationFile | [Redacted CSV Row](#selecting-redacted-csv-rows) | see [tna:hasPresentationManifestationFile Source Detail](#tnahaspresentationmanifestationfile-source-detail) |                                                             |
| tna:isRedactionOf                    | [Selected CSV Row](#selecting-the-csv-row)       | see [tna:isRedactionOf Source Detail](#tnaisredactionof-source-detail)                                       |                                                             |
| tna:isPresentationOff                | [Selected CSV Row](#selecting-the-csv-row)       | see [tna:isPresentationOff Source Detail](#tnaispresentationoff-source-detail)                               |                                                             |

##### tna:hasRedactedFile Source Detail

1. The XSLT iterates through [Redacted CSV Row(s)](#selecting-redacted-csv-rows)
   which **have** an "identifier" column which is not empty.

2. Providing an "identifier" column value of the
   [Redacted CSV Row](#selecting-redacted-csv-rows) matches
   the following criteria:
  * Contains An underscore "_" character
  * Followed by a capital "**R**" character
  * Followed by one or more Numbers (0 to 9)
  * Followed by a full-stop "." character
  * (i.e. "identifier_string<strong>_R123.</strong>567")

3. A `tna:hasRedactedFile` element will be produced
   with the value of the "identifier" column (see step 1),
   with everything found before
   the [CSV File Substitution Path](#csv-file-substitution-path)
   stripped out and removed.

##### tna:hasPresentationManifestationFile Source Detail

1. The XSLT iterates through [Redacted CSV Row(s)](#selecting-redacted-csv-rows)
   which **have** an "identifier" column which is not empty.

2. Providing an "identifier" column value of the
   [Redacted CSV Row](#selecting-redacted-csv-rows) matches
   the following criteria:
  * Contains An underscore "_" character
  * Followed by a capital "**P**" character
  * Followed by one or more Numbers (0 to 9)
  * Followed by a full-stop "." character
  * (i.e. "identifier_string<strong>_P123.</strong>567")

3. A `tna:hasPresentationManifestationFile` element will be produced
   with the value of the "identifier" column (see step 1),
   with everything found before
   the [CSV File Substitution Path](#csv-file-substitution-path)
   stripped out and removed.

##### tna:isRedactionOf Source Detail

1. The XSLT checks to see if the "identifier" column
   value of the [Selected CSV Row](#selecting-the-csv-row)
   is not empty, in which case continue to step 2.

2. Providing an [File Path](#file-path) matches
   the following criteria
  * Contains An underscore "_" character
  * Followed by a capital "**R**" character
  * Followed by one or more Numbers (0 to 9)
  * Followed by a full-stop "." character
  * (i.e. "file_path<strong>_R123.</strong>567")

3. A `tna:isRedactionOf` element will be produced
   with the value of the "identifier" column (see step 1),
   with everything found before
   the [CSV File Substitution Path](#csv-file-substitution-path)
   stripped out and removed.

##### tna:isPresentationOff Source Detail

1. The XSLT checks to see if the "identifier" column
   value of the [Selected CSV Row](#selecting-the-csv-row)
   is not empty, in which case continue to step 2.

2. Providing an [File Path](#file-path) matches
   the following criteria
  * Contains An underscore "_" character
  * Followed by a capital "**P**" character
  * Followed by one or more Numbers (0 to 9)
  * Followed by a full-stop "." character
  * (i.e. "file_path<strong>_P123.</strong>567")

3. A `tna:isPresentationOff` element will be produced
   with the value of the "identifier" column (see step 1),
   with everything found before
   the [CSV File Substitution Path](#csv-file-substitution-path)
   stripped out and removed.

### Observations and Notes

#### XSLT relies on SecurityTag element

At the moment of writing this document, The XSLT **assumes**
the `SecurityTag` element is present in a source XIP
document.

If the `SecurityTag` was not present in a source
`DeliverableUnit`, then the very first element of the
output `DeliverableUnit` would be a `Metadata` element
and all prior elements to that wouldn't be copied across.

The `SecurityTag` element is not a mandatory element
according to the XIP XML Schema.

### cs-part-schemas-uri Sample XML Structure

```XML
<result xmlns="http://nationalarchives.gov.uk/dir/catalogue/api">
  <schema>metadata_TEST1Y19HS000.csvs</schema>
  <schema>closure.csvs</schema>
</result>
```

### cs-series-uri Sample XML structure

```XML
<series xmlns="http://nationalarchives.gov.uk/dri/catalogue/api/dms">
  <label>TEST_1</label>
  <identifier>TEST_1</identifier>
  <creatingBody>TNA developers</creatingBody>
  <counter>2010</counter>
  <isPartOfCollection>aabfd6d0-916f-46c0-b6fd-8b1214fa0fb9</isPartOfCollection>
  <fileAsDeliverableUnit>true</fileAsDeliverableUnit>
</series>
```

### metadata-csv-xml-path Sample XML structure

```XML
<root>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2018-10-02T14:53:11</elem>
    <elem name="rights_copyright">BBC,ITV,Crown Copyright,SP at TNA</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">content</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum"/>
    <elem name="folder">folder</elem>
    <elem name="row_id">content</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2005-01-01T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">dir1</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir1/</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum"/>
    <elem name="folder">folder</elem>
    <elem name="row_id">dir1</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2003-11-17T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier">Other format version identifier</elem>
    <elem name="held_by">Another department</elem>
    <elem name="file_name">d1f1.tif</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir1/d1f1.tif</elem>
    <elem name="description">test file 1</elem>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language">english</elem>
    <elem name="checksum">c0411a20ba9129118c062e88d8de50b214d17d56</elem>
    <elem name="folder">file</elem>
    <elem name="row_id">d1f1</elem>
    <elem name="file_name_translation_language">welsh</elem>
    <elem name="session">some session</elem>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation">new file name translation</elem>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2003-11-11T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">d1f2.tif</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir1/d1f2.tif</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum">aeceaec7fc12fb103ab36f4183339f5378e9c972</elem>
    <elem name="folder">file</elem>
    <elem name="row_id">d1f2</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2003-10-01T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">d1f3.tif</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir1/d1f3.tif</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum">74ce5b1f514f67193121db7d291db174597d57b6</elem>
    <elem name="folder">file</elem>
    <elem name="row_id">d1f3</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2003-10-01T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">dir2</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir2/</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum"/>
    <elem name="folder">folder</elem>
    <elem name="row_id">dir2</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2003-10-01T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">d2f1.tif</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir2/d2f1.tif</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum">c0411a20ba9129118c062e88d8de50b214d17d56</elem>
    <elem name="folder">file</elem>
    <elem name="row_id">d2f1</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
  <row>
    <elem name="physical_condition">No sound. Low resolution - reasonable quality.</elem>
    <elem name="used_footage_duration_in_hours_mins_and_secs">00:00:05 (footage begins at 00:00:04
      and ends at 00:00:09)</elem>
    <elem name="date_last_modified">2003-10-01T00:00:00</elem>
    <elem name="rights_copyright">SP at TNA, Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">d2f2.mp4</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir2/d2f2.mp4</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs">00:00:09</elem>
    <elem name="related_material">Transcript at SP12345</elem>
    <elem name="original_format">Video - VHS</elem>
    <elem name="file_name_language"/>
    <elem name="checksum">aeceaec7fc12fb103ab36f4183339f5378e9c972</elem>
    <elem name="folder">file</elem>
    <elem name="row_id">d2f2</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department">REF/123/1234</elem>
  </row>
  <row>
    <elem name="physical_condition"/>
    <elem name="used_footage_duration_in_hours_mins_and_secs"/>
    <elem name="date_last_modified">2003-10-01T00:00:00</elem>
    <elem name="rights_copyright">Crown Copyright</elem>
    <elem name="other_format_version_identifier"/>
    <elem name="held_by">The National Archives, Kew</elem>
    <elem name="file_name">name.tif</elem>
    <elem name="identifier">file:/test/TEST1Y19HS001/TEST_1/content/dir2/name.tif</elem>
    <elem name="description"/>
    <elem name="video_or_audio_length_in_hours_mins_and_secs"/>
    <elem name="related_material"/>
    <elem name="original_format"/>
    <elem name="file_name_language"/>
    <elem name="checksum">74ce5b1f514f67193121db7d291db174597d57b6</elem>
    <elem name="folder">file</elem>
    <elem name="row_id">d2f3</elem>
    <elem name="file_name_translation_language"/>
    <elem name="session"/>
    <elem name="legal_status">Public Record(s)</elem>
    <elem name="file_name_translation"/>
    <elem name="former_ref_department"/>
  </row>
</root>
```