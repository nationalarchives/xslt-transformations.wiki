## Custom Data Types

### Reverse Sequential Date

An `xs:string` which represents a Date in the format `YYYYMMDD`, e.g.:
```
20211215
```

### Pretty Reverse Sequential Date

An `xs:string` which represents a Date in the format `YYYY Mmm DD`, e.g.:
```
2021 Dec 15
```

### Pretty Reverse Sequential Date Range

An `xs:string` which represents a Date Range in the format:
```
2021 Dec 15 - 2024 Jan 18
```

### Slash Date

An `xs:string` which represents a Date in the format `DD/MM/YYYY`, e.g.:
```
18/01/2024
```

### Catalogue Date

A very flexible format "Catalogue Date" (xs:string), allows any one
of the following formats, listed below:

* `1915`
* `1915 Jan`
* `1915 Jan 01`
* `Jan 1915`
* `01 Jan 1915`
* `01/Jan/1915`
* `Jan/1915`

### Catalogue Date Range

A range format, building upon the "Catalogue Date" format above.

This has the format of `$value1-$value2`, where both `$value1` and `$value2`
are valid "Catalogue Dates", separated by a `-` with no spaces.

Some examples below:

```
1915-1916
1915 Jan-1916
01 Jan 1915-Apr/1917
```
