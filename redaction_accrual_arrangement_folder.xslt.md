# redaction_accrual_arrangement_folder.xslt

This document covers the `redaction_accrual_arrangement_folder.xslt`, how it works
from a high level as well as more detailed information.

**Document Status: ** This page is a work in progress

## High Level View

* This XSLT is able to Move files on disk from one directory to another
* This XSLT makes minor changes to XIP documents, reflecting the moved files

## Transform Info

| Name            | Value              |
|-----------------|--------------------|
| Type            | Identity Transform |
| Input Document  | XIP Document       |
| Result Document | XIP Document       |
| Parameters      | 2 Parameters       |

## 1. Changes to the XIP document, made by the XSLT

The XSLT has the potential to update
all values across 2 XPaths, namely

* `/XIP/Files/File/WorkingPath`
* `/XIP/DeliverableUnits/Manifestation/ManifestationFile/Path`

### ManifestationFile Path



### File WorkingPath

## 2. External File movements, executed by the XSLT

**TECHNICAL NOTE:** The XSLT makes use of a
custom TNA Java/Scala function
called "move-file" which must be
included in the JVMs Classpath at runtime.