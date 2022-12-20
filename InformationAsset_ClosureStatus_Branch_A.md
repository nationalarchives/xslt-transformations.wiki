## ClosureStatus Element (via xip-to-bia-v4-a.xslt)

The XSLT looks at the presence of 3 items within a `c:closure`
element, when determining how a `ClosureStatus` element will be produced.

| Item Name                      | XPath Location                                                             |
|--------------------------------|----------------------------------------------------------------------------|
| **Document Closure Status**    | DeliverableUnit/Metadata/tna:metadata/c:closure/c:documentClosureStatus    |
| **Description Closure Status** | DeliverableUnit/Metadata/tna:metadata/c:closure/c:descriptionClosureStatus |
| **Title Closure Status**       | DeliverableUnit/Metadata/tna:metadata/c:closure/c:titleClosureStatus       | 

## Logic

The XSLT uses the Logic Below for determining the Output Value of the `ClosureStatus` Element.

| Condition                                                                                                                                                                                                                                                                         | Produces Text Value |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| _(_ **Document Closure Status** = `"OPEN"` **_AND_**<br/>_(_ **Description Closure Status** = `"OPEN"` **_OR_**<br/>**Description Closure Status** = `""` _)_ _)_<br/>**_AND_**<br/>**_(_ Title Closure Status** = `"OPEN"` **_OR_**<br/>**Title Closure Status** = `""` _)_      | **0**               |
| **Document Closure Status** = `"CLOSED"` **_AND_**<br/>_(_ **Description Closure Status** = `"OPEN"` **_OR_**<br/>**Title Closure Status** = `"OPEN"` _)_                                                                                                                         | **D**               |
| **Document Closure Status** = `"CLOSED"` **_AND_**<br/>_(_ **Description Closure Status** = `"CLOSED"` **_OR_**<br/>**Description Closure Status** = `""` _)_ **_AND_**<br/>_(_ **Title Closure Status** = `"CLOSED"` **_OR_**<br/>**Title Closure Status** = `""` _)_            | **C**               |
| None of the above                                                                                                                                                                                                                                                                 | **UNKNOWN**         |
