## CoveringDates Element (via xip-to-bia-v4-a.xslt)

The expected format of `CoveringDates` appears to be a "Reverse Sequential Date"
OR a "Reverse Sequential Date Range".

It is possible for the XSLT to produce another format in place of this
depending on the source data.

The XSLT looks at the following XPath locations to determine the CoveringDates 

| XPath Source Location                                   | Preference | Expects                              |
|---------------------------------------------------------|------------|--------------------------------------|
| $cataloguing/tna:hearing_date                           | 1          | Slash Date                           |
| $cataloguing/tna:curatedDate                            | 2          | dateTime, raw text                   |
| $cataloguing/dc:coverage/tna:dateRange                  | 3          | raw text                             |
| $cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate | 4          | raw text                             |
| $cataloguing/dc:coverage (see dc:coverage)              | 5          | date, dateTime, slash date, raw text |
| $metadata//dc:modified                                  | 7          | dateTime                             |

$cataloguing/tna:hearing_date (expects a "slash date" like "23/04/2022")

$cataloguing/tna:curatedDate
If value is a xs:dateTime, will produce a Reverse Sequential Date
Otherwise will just pipe through the value as is

$cataloguing/dc:coverage/tna:dateRange (Passes through as is)

$cataloguing/dc:coverage/tna:CoveringDates/tna:fullDate (Passes through as is)

IF $cataloguing/dc:coverage
start_date = $cataloguing/dc:coverage/tna:CoveringDates/tna:startDate
expects format: dateTime, date, slash date, or regular text

end_date = $cataloguing/dc:coverage/tna:CoveringDates/tna:endDate
expects format: dateTime, date, slash date, or regular text

IF end_date EXISTS, take from there
OTHERWISE IF $metadata//dc:modified EXISTS
    take from $metadata//dc:modified, expects xs:dateTime
....

IF $start_date = $end_date OR $end_date is EMPTY
    $start_date
else
    $start_date - $end_date

