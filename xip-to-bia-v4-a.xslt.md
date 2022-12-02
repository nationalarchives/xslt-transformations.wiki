# xip-to-bia-v4-a.xslt

This document covers the `xip-to-bia-v4-a.xslt`, how it works
from a high level as well as more detailed information.

This is a document is currently a **WORK IN PROGRESS**.

## High Level View

* This XSLT converts XIP documents into BIA documents
* The BIA Format is a custom TNA XML format, defined by TNA / Discovery. 

## Medium Level View

This XSLT includes 5 other XSLTs, directly or transitively

| XSLT                                             | Lines of code (2nd Dec 2022)  |
|--------------------------------------------------|-------------------------------|
| xip-to-bia-v4-a.xslt                             | 520                      |
| xip-to-bia-v4-b.xslt                             | 213                      |
| xip-to-bia-v4-templates.xslt                     | 656                      |
| xip-to-bia-v4-functions.xslt                     | 660                      |
| xip-to-bia-v4-transcription-scope-template.xslt  | 299                      |
| xip-to-bia-coverage-date-functions.xslt          | 297                      |
| **TOTAL**                                        | **2,645**                     |

## Transform Info

| Name            | Value                          |
|-----------------|--------------------------------|
| Type            | Document-To-Document Transform |
| Input Document  | XIP Document                   |
| Result Document | BIA Document                   |
| Parameters      | 3 Required Parameters          |

