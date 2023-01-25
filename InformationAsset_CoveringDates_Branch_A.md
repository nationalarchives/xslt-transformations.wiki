## CoveringDates Element (via xip-to-bia-v4-a.xslt)

The expected format of `CoveringDates` appears to be a [Pretty Reverse Sequential Date](Custom-Datatypes#pretty-reverse-sequential-date)
OR a [Pretty Reverse Sequential Date Range](Custom-Datatypes#pretty-reverse-sequential-date-range).

It is possible for the XSLT to produce another format in place of this
depending on the source data.

The XSLT looks at the following XPath locations to determine the CoveringDates 

| XPath Source Location                                                                             | Preference | Expects                                                             |
|---------------------------------------------------------------------------------------------------|------------|---------------------------------------------------------------------|
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:hearing_date                           | 1          | [Slash Date](Custom-Datatypes#slash-date)                           |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:curatedDate                            | 2          | dateTime, raw text                                                  |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:dateRange                  | 3          | raw text (passes straight through)                                  |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate | 4          | raw text (passes straight through)                                  |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage (see **Taking a Date Range**)  | 5          | date, dateTime, [slash date](Custom-Datatypes#slash-date), raw text |
| DeliverableUnit/Metadata/tna:metadata//dc:modified                                                | 6          | dateTime                                                            |

### Taking a Date Range

If a higher preference date has not been obtained and the
`dc:coverage` element exists, the XSLT will Attempt
to build a Date Range and produce a [Pretty Reverse Sequential Date Range](Custom-Datatypes#pretty-reverse-sequential-date-range).

The XSLT will first try to find a **start date** and an
**end date**.

If it is unable to find an end date, or if the end date
it does find happens to be the same as the start date,
then it will simply show a single [Pretty Reverse Sequential Date](Custom-Datatypes#pretty-reverse-sequential-date)
and not a [Range](Custom-Datatypes#pretty-reverse-sequential-date-range).

#### Logic for determining the Range Start Date

The XSLT looks to find a **start date** from the XPath location:

```XPath
DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:CoveringDates/tna:startDate
```

#### Logic for finding the Range End Date

The XSLT looks to find an **end date** from XPath locations:

| XPath Location                                                                                   | Preference | Expects                                                                |
|--------------------------------------------------------------------------------------------------|------------|------------------------------------------------------------------------|
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:CoveringDates/tna:endDate | 1          | dateTime, date, [slash date](Custom-Datatypes#slash-date), or raw text |
| DeliverableUnit/Metadata/tna:metadata//dc:modified                                               | 2          | dateTime                                                               | 

