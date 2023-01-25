## CoveringFromDate Element (via xip-to-bia-v4-a.xslt)

## Source data locations

The XSLT looks at the following locations to find a value for
the `CoveringFromDate` element. 

| XPath                                                    | Preference | XSLT Expects                                                                                                                                                                      |
|----------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| $cataloguing/tna:hearing_date                            | 1          | [Slash Date](Custom-Datatypes#slash-date)                                                                                                                                         |
| $cataloguing/tna:curatedDate                             | 2          | xs:dateTime, [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)                                                     |
| $cataloguing/dc:coverage/tna:dateRange                   | 3          | [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)                                                                  |
| $cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate  | 4          | [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range)                                                                  |
| $cataloguing/dc:coverage/tna:CoveringDates/tna:startDate | 5          | xs:date, xs:dateTime, [Slash Date](Custom-Datatypes#slash-date), [Catalogue Date](Custom-Datatypes#catalogue-date), [Catalogue Date Range](Custom-Datatypes#catalogue-date-range) |
| $metadata//dc:modified                                   | 6          | xs:dateTime                                                                                                                                                                       |

If a suitable value is found at an XPath location in the expected format,
a `CoveringFromDate` element will be produced
in [Reverse Sequential Date](Custom-Datatypes#reverse-sequential-date) format.

Where a value is found that happens to be a
[Range](Custom-Datatypes#catalogue-date-range), the Start Date will be used.

When no suitable source date is found, the `CoveringFromDate` element
will not be produced.

### Mapping Rules from a Catalogue Date to a Reverse Sequential Date

TODO, Explaining how full dates are created 