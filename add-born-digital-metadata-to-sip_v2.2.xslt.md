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

## Terms

### Part Id

The "Part Id", is taken from the
first `DeliverableUnit`'s Catalogue Reference, i.e.

```XPath
/XIP/DeliverableUnits/DeliverableUnit[1]/CatalogueReference
```

### CSV File Substitution Path

The "CSV File Substitution Path", is created by taking the
first `identifier` found within the Metadata CSV/XML
(i.e. from the first row) and combining it with
a portion of the [Part Id](#part-id).

* Let's say the [Part Id](#part-id) was "NXYZ1Y19HS001/ITEM_55"
* And that the first `identifier`found in Metadata CSV/XML was "file:/work/NXYZ1Y19HS001/ITEM_55/content/"
* The "CSV File Substitution Path" would then be "file:/work/NXYZ1Y19HS001/"

## Understanding the Metadata/CSV File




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

### Finding the Metadata CSV Row for a DeliverableUnit

There may be an associated CSV Row in the Metadata/CSV file for a `DeliverableUnit`, however
to find/determine this particular row involves some logic.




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