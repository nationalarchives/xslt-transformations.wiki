## ScopeContent Element (via xip-to-bia-v4-a.xslt)

The XSLT will always produce a `ScopeContent` element
and a child `Description` element within that.

This page documents the logic of what value is
inserted into this child `Description` element of `ScopeContent`.

The data found within the `ScopeContent` / `Description` element feeds through
to the **Description Area** when viewing a
Record on the [Discovery Website](https://discovery.nationalarchives.gov.uk/details/r/f4c21818bb954326a7bf52c3755fab80).

![Discovery Website Screenshot](/home/work/Documents/tna/wiki/images/scope-content-example.png)

It is important to note that the XSLT, in some cases produces
text content which is Semi-Structured / **escaped** XML content
within the Description element.

This is because the XML Schema definition for [ScopeContent / Description](../blob/main/src/main/resources/TransferMessages_Command.xsd#L181)
only supports text, but not additional markup.

See the following hypothetical example:

```XML
<ScopeContent>
  <Description>
      A sample description 
      &amp;lt;lb/&amp;gt; Department: Office1
      &amp;lt;lb/&amp;gt; Category: Boxes
      &amp;lt;scopecontent&amp;gt;
        &amp;lt;language name=&quot;English&quot;&amp;gt;
          &amp;lt;filename&amp;gt; file.txt &amp;lt;/filename&amp;gt;
        &amp;lt;/language&amp;gt;
      &amp;lt;/scopecontent&amp;gt;
  </Description>
</ScopeContent>
```

| Condition                                                                                                                   | Preference | For further details, Goto Section                |
|-----------------------------------------------------------------------------------------------------------------------------|------------|--------------------------------------------------|
| DeliverableUnit/Metadata/tna:metadata/rdf:RDF/tna:DigitalFolder/tna:transcription/tnatrans:Transcription **Element Exists** | 1          | [1. Transcription Element Exists](#c1)           |
| DeliverableUnit/Metadata/tna:metadata/c:closure/c:descriptionClosureStatus = `"CLOSED"`                                     | 2          | [2. Description Closure Status is CLOSED](#c2)   |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:itemDescription **Element Exists**                               | 3          | [3. Item Description Element Exists](#c3)        |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/tna:session **Element Exists**                                       | 4          | [4. tna:session Element Exists](#c4)             |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:description **Element Exists**                                    | 5          | [5. dc:description Element Exists](#c5)          |
| DeliverableUnit/Metadata/tna:metadata//tna:Cataloguing/dc:title[@xml:lang='English'] **Element Exists**                     | 6          | [6. An **English** dc:title Element Exists](#c6) |

## <a name="c1"></a>1. Transcription Element Exists

The XSLT looks for a `Transcription` element
with the namespace `http://nationalarchives.gov.uk/dri/transcription`
and then takes data from the following elements to build
a `scopecontent` XML block, that is **ESCAPED**, so to appear
as a single Text String within `ScopeContent` / `Description`.

### Elements used

* **forenames**
* **forenamesOther**
* **surname**
* **surnameOther**
* **officialNumber**
* **otherOfficialNumber**
* **derivedBirthDateDay** or **birthDateDay**  
* **derivedBirthDateMonth** or **birthDateMonth**
* **derivedBirthDateYear** or **birthDateYear**
* **placeOfBirth**

Consider the following Source XML Snippet;

### Source XIP Example Snippet

```XML
<tna:DigitalFolder rdf:about="http://datagov.nationalarchives.gov.uk/66/FCO/37/TQM/Z">
  <tna:transcription>
    <Transcription xmlns="http://nationalarchives.gov.uk/dri/transcription">

      <forenames>Alex</forenames>
      <forenamesOther>Andrew</forenamesOther>

      <surname>Smith</surname>
      <surnameOther>Jones</surnameOther>

      <officialNumber>123123123</officialNumber>
      <otherOfficialNumber>999123555</otherOfficialNumber>


      <birthDateDay>24</birthDateDay>
      <birthDateMonth>8</birthDateMonth>
      <birthDateYear>1981</birthDateYear>

      <derivedBirthDateDay>29</derivedBirthDateDay>
      <derivedBirthDateMonth>12</derivedBirthDateMonth>
      <derivedBirthDateYear>1976</derivedBirthDateYear>

      <placeOfBirth>Evesham</placeOfBirth>
      
    </Transcription>
  </tna:transcription>
</tna:DigitalFolder>
```

### Result BIA ScopeContent (**Unescaped** XML)

The following XML Snippet shows how the XIP Snippet Above
would route through to the ScopeContent, the XML shown below
is **Unescaped** for Brevity, where in reality it is **Escaped XML**. 

```XML
<ScopeContent>
  <Description> <!-- Unescaped Content Inside -->
    <scopecontent>
      <p>Name: <persname><emph altrenderer="forenames">Alex</emph>
      <emph altrenderer="surname">Smith</emph>
      </persname> alias <persname altrenderer="alias">
      <emph altrenderer="forenames">Andrew</emph>
      <emph altrenderer="surname">Jones</emph></persname>.</p>
      <p>Official Number: <num type="serviceNumber">123123123</num>.</p>
      <p>Other Official Number: <num type="serviceNumber">999123555</num>.</p>
      <p>Date of Birth: <date type="dateOfBirth">[29 12 1976]</date>.</p>
      <p>Place of Birth: <geogname role="placeOfBirth">Evesham</geogname>.</p>
      <p>An Example Description</p>
    </scopecontent>
  </Description>
</ScopeContent>
```

## <a name="c2"></a>2. Description Closure Status is CLOSED

The value of `ScopeContent` is directly sourced from the XPath:

```XPath
DeliverableUnit/Metadata/tna:metadata/c:closure/c:descriptionAlternate
```

If the `c:descriptionAlternate` element does not exist, the XSLT
will give a value of:

`"Alternate Description for item missing! Item: "`
followed by all the Text values contained within the `tna:metadata` element.

## <a name="c3"></a>3. Item Description Element Exists

The value is taken directly from `tna:itemDescription`
within `tna:Cataloguing`, unaltered.

## <a name="c4"></a>4. tna:session Element Exists

The XSLT will produce the text value (Including **Escaped XML**):

```XML
<p>Session: $session<lb/>
```

Where `$session` is the value of the `tna:session` element.

### tna:session_date and tna:hearing_date content

The XSLT then **assumes that there will always** be
either a `tna:session_date` element OR a
`tna:hearing_date` element.

In the scenario there is a `tna:session_date` element,
within the `$cataloguing` section, the following is
emitted (closing the `p` tag):

```XML
Session date: $session_date</p>
```

In the scenario there is a `tna:hearing_date` element,
within the `$cataloguing` section, the following is
emitted (closing the `p` tag, and adding extra content):

```XML
Hearing date: $hearing_date</p>
<p>The transcript is held within the
  <extref href="$webArchiveUrl">archived inquiry webpage</extref>
</p>
```

* `$hearing_date` comes directly from the `tna:hearing_date` element.
* `$webArchiveUrl` comes directly from the `tna:webArchiveUrl` element.

### tna:witness_list_1

Providing a `tna:witness_list_1` element exists within
`tna:Cataloguing`, additional content will be produced
where it searches for **numbered** `witness_list_N` elements and
their according siblings, i.e. processing `tna:withness_list_1`,
followed by `tna_witness_list_2` (if it exists), and so on, it
will include `withness_list_N` items from 1 up to and including 5.

The following XML elements are searched for (and used).

* **tna:witness_list\__N_**
* **tna:subject_role\__N_**
* **tna:case_id\__N_**
* **case_name\__N_**
* **tna:case_summary**_N 
* **tna:case_summary\__N_\_judgment**
* **tna:case_summary\__N_\_reasons_for_judgment**
* **tna:hearing_start_date\__N_**
* **tna:hearing_end_date\__N_**

The following table shows a before and after
snapshot source XIP content and how this results
in a BIA ScopeContent Description.

#### Source XIP Content

```XML
<tna:Cataloguing>
  <tna:session_date rdf:datatype="xs:string">2001-01-01</tna:session_date>
  <tna:session>This is a test</tna:session>
  <tna:witness_list_1>Name of Witness List</tna:witness_list_1>
  <tna:subject_role_1>The Subject 1 Role</tna:subject_role_1>
  <tna:case_id_1>X93JSKS</tna:case_id_1>
  <tna:case_name_1>Dog in the park</tna:case_name_1>
  <tna:case_summary_1>A dog walked in a park</tna:case_summary_1>
  <tna:case_summary_1_judgment>The dog was guilty</tna:case_summary_1_judgment>
  <tna:case_summary_1_reasons_for_judgment>The dog was seen in the park</tna:case_summary_1_reasons_for_judgment>
  <tna:hearing_start_date_1>2001-01-01</tna:hearing_start_date_1>
  <tna:hearing_end_date_1>2001-01-02</tna:hearing_end_date_1>
</tna:Cataloguing>
```

#### Result BIA Content (UNESCAPED)

The XML Markup inside `Description` below is Unescaped
in this Documentation only, for the purposes of readability.

The content of `Description` is actually one text string,
where any XML content has been escaped.

```XML
<ScopeContent>
  <Description><p>Session: This is a test<lb/>
    Session date: 2001 Jan 01</p>
    
    <p> Witness(es):<lb/>
  
      <p>CASE ID: X93JSKS<lb/>
         Case name: Dog in the park<lb/>
         Case summary: A dog walked in a park<lb/>
  
         The dog was guilty<lb/>
         The dog was seen in the park<lb/>
  
         Hearing start date:  2001 Jan 01 <lb/>
  
         Hearing end date: 2001 Jan 02</p>
       
         Name of Witness List<lb/>
         Subject/Role: The Subject 1 Role<lb/>
    </p>
  </Description>
</ScopeContent>
```

## <a name="c5"></a>5. dc:description Element Exists

If the `dc:description` element exists, the value will be
taken:

1. Directly from `$cataloguing/dc:description`
2. Optionally Suffixed with info from [tna:internalGovernmentDepartment, if it exists](#c5a)
3. Optionally Suffixed with info from [tna:category, if it exists](#c5b)

### <a name="c5a"></a>5a. tna:internalGovernmentDepartment suffix

If the element `$cataloguing/tna:internalGovernmentDepartment` exists,
then the existing `ScopeContent` value is suffixed with

```<lb/> Department: $internalGovernmentDepartment```

Where `$internalGovernmentDepartment` is whatever value
was contained within the `tna:internalGovernmentDepartment` element

### <a name="c5b"></a>5b. tna:category suffix

If the element `$cataloguing/tna:category` exists,
then the existing `ScopeContent` value is suffixed with

```<lb/> Category: $category```

Where `$category` is whatever value
was contained within the `tna:category` element

## <a name="c6"></a>6. An **English** dc:title Element Exists

The XSLT creates (**Escaped XML**),
providing there is at least 1 `dc:title` element **with
an** `xml:lang="English"` attribute, which is contained in the
the `DeliverableUnit` we are processing, e.g.

```XML
<DeliverableUnit>
  <Metadata>
    <tna:metadata>
      <tna:Cataloguing>
        <!-- The presence of the following element,
             Triggers off this logic -->
        <dc:title xml:lang="English">A-wonderful-adventure.txt</dc:title>
          
        <!-- Alternative  -->
        <dc:title xml:lang="Welsh">Antur-Fendigedig.txt</dc:title>
      </tna:Cataloguing>
    </tna:metadata>
  </Metadata>
</DeliverableUnit>
```

The **Escaped XML**, will be appended to
the `ScopeContent` / `Description` value, ultimately, it may look
something like this (_XML **unescaped** for simplcity_):

```XML
<scopecontent>
  <language name="English">
    <filename>A-wonderful-adventure.txt</filename>
  </language>
  <language name="Welsh">
    <filename>Antur-Fendigedig.txt</filename>
  </language>
</scopecontent>
```

1. The XSLT currently on supports writing out `language`
   blocks for `"English"` and `"Welsh"`, but nothing further.
2. The logic to produce this semi-structured markup is ONLY
   triggered providing there is at least ONE `dc:title` which is
   defined as `"English"`, it will not be triggered off if this
   is not present, no matter how many other `dc:title` elements
   there may be.
