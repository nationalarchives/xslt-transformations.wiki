# create-closure.xslt

This document covers the `create-closure.xslt`,
how it works from a high level as well as more detailed information.

**DOCUMENT STATUS:** This document is a WORK IN PROGRESS.

## High Level View

This XSLT transform takes an existing XIP document
and produces a Closures XML Document

```XML
<c:closures xmlns:c="http://nationalarchives.gov.uk/dri/closure">
  <!-- content -->
</c:closures>
```

## Transform Info

| Name            | Value                               |
|-----------------|-------------------------------------|
| Type            | Identity Transform                  | 
| Input Document  | XIP Document                        |
| Result Document | closures Document                   |
| Parameters      | 5 Parameters (3 Required to be set) |

### Global XSLT Parameters

| Name                 | Description                                     | MANDATORY |
|----------------------|-------------------------------------------------|-----------|
| closure-csv-xml-path | Path to a Closure CSV XML file                  | YES       |
| series               | A Series value (A string), e.g. "HO_519"        | YES       |
| unit-id              | A Unit ID value (A string), e.g. "HO519Y13S001" | YES       |

## Global Terms

