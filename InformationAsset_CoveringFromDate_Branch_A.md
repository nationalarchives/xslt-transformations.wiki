## CoveringFromDate Element (via xip-to-bia-v4-a.xslt)

## Source data locations

The XSLT looks at the following locations to find a value for
the `CoveringFromDate` element.

| XPath                                                                                              | Preference | XSLT Expects                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:hearing_date                            | 1          | [Slash Date](Custom-Datatypes#slash-date)                                                                                                                                           |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:curatedDate                             | 2          | xs:dateTime, [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)                                                       |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:dateRange                   | 3          | [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)                                                                    |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate  | 4          | [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)                                                                    |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:coverage/tna:CoveringDates/tna:startDate | 5          | xs:date, xs:dateTime, [Slash Date](Custom-Datatypes#slash-date), [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)   |
| DeliverableUnit/Metadata/tna:metadata//dc:modified                                                 | 6          | xs:dateTime                                                                                                                                                                         |

If a suitable value is found at an XPath location in the expected format,
a `CoveringFromDate` element will be produced
in [Reverse Sequential Date](Custom-Datatypes#reverse-sequential-date) format.

Where a value is found that happens to be a
[Range](Custom-Datatypes#catalogue-date-range), the Start/From Date
from the range will be used.

When no suitable from/start date is found, the `CoveringFromDate` element
will not be produced.

### Mapping Rules: "**From** Catalogue Date" -> "Reverse Sequential Date"

The [Reverse Sequential Date](Custom-Datatypes#reverse-sequential-date)
format is `YYYYMMDD` (Includes day, month and year), but a
[Catalogue Date](Custom-Datatypes#catalogue-date) may only contain a month
and a year, or in some cases just a year.

* If the [catalogue date](Custom-Datatypes#catalogue-date) doesn't include a month, January is chosen
* If the [catalogue date](Custom-Datatypes#catalogue-date) doesn't include a day of month, then the 1st of the month is chosen

#### Examples

The table below shows some sample inputs/outputs when producing the
`CoveringFromDate` element from the determined "from date".

| Input      | Output   |
|------------|----------|
| 1915 Apr 5 | 19150405 |
| Apr/1915   | 19150401 |
| 1915       | 19150101 |
