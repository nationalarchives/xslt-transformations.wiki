# InformationAsset, when built by xip-to-bia-v4-a.xslt

When a source `DeliverableUnit` contains a `metadata`
element from the namespace `http://nationalarchives.gov.uk/metadata/tna#`
the `xip-to-bia-v4-a.xslt` will continue to run
and produce an `InformationAsset` element, without branching off to (Branch B).

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">

  <DeliverableUnit>
    <Metadata>
      <!-- This keeps us processing (Branch A) -->
      <tna:metadata xmlns:tna="http://nationalarchives.gov.uk/metadata/tna#" />
    </Metadata>
  </DeliverableUnit>

</XIP>
```

## InformationAsset (Branch A) Reference

Click an element below to see how it gets built
from the original `DeliverableUnit` when using **Code Branch A**. 

&lt;InformationAsset&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;IAID /&gt;](InformationAsset_IAID_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;SourceLevelId /&gt;](InformationAsset_SourceLevelId_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ParentIAID /&gt;](InformationAsset_ParentIAID_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Reference /&gt;](InformationAsset_Reference_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CatalogueId /&gt;](InformationAsset_CatalogueId_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Language /&gt;](InformationAsset_Language_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;LegalStatus /&gt;](InformationAsset_LegalStatus_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;FormerReferenceDep /&gt;](InformationAsset_FormerReferenceDep_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;FormerReferencePro /&gt;](InformationAsset_FormerReferencePro_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Title /&gt;](InformationAsset_Title_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;MapDesignation /&gt;](InformationAsset_MapDesignation_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CreatorName /&gt;](InformationAsset_CreatorName_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CoveringDates /&gt;](InformationAsset_CoveringDates_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;PhysicalDescriptionExtent /&gt;](InformationAsset_PhysicalDescriptionExtent_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;PhysicalDescriptionForm /&gt;](InformationAsset_PhysicalDescriptionForm_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Dimensions /&gt;](InformationAsset_Dimensions_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;MapScaleNumber /&gt;](InformationAsset_MapScaleNumber_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;PhysicalCondition /&gt;](InformationAsset_PhysicalCondition_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;HeldBy /&gt;](InformationAsset_HeldBy_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Note /&gt;](InformationAsset_Note_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;AccessConditions /&gt;](InformationAsset_AccessConditions_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureType /&gt;](InformationAsset_ClosureType_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureCode /&gt;](InformationAsset_ClosureCode_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RecordOpeningDate /&gt;](InformationAsset_RecordOpeningDate_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ClosureStatus /&gt;](InformationAsset_ClosureStatus_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RestrictionOnUse /&gt;](InformationAsset_RestrictionOnUse_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ImmediateSourceOfAcquisition /&gt;](InformationAsset_ImmediateSourceOfAcquisition_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CustodialHistory /&gt;](InformationAsset_CustodialHistory_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;AccumulationDates /&gt;](InformationAsset_AccumulationDates_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;AppraisalInformation /&gt;](InformationAsset_AppraisalInformation_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Accruals /&gt;](InformationAsset_Accruals_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;LocationOfOriginals /&gt;](InformationAsset_LocationOfOriginals_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CopiesInformation /&gt;](InformationAsset_CopiesInformation_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ScopeContent /&gt;](InformationAsset_ScopeContent_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;RelatedMaterials /&gt;](InformationAsset_RelatedMaterials_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;SeparatedMaterials /&gt;](InformationAsset_SeparatedMaterials_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Arrangement /&gt;](InformationAsset_Arrangement_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;PublicationNote /&gt;](InformationAsset_PublicationNote_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;UnpublishedFindingAids /&gt;](InformationAsset_UnpublishedFindingAids_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;AdministrativeBackground /&gt;](InformationAsset_AdministrativeBackground_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CorporateNames /&gt;](InformationAsset_CorporateNames_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;PersonalNames /&gt;](InformationAsset_PersonalNames_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Places /&gt;](InformationAsset_Places_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Subjects /&gt;](InformationAsset_Subjects_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;BatchId /&gt;](InformationAsset_BatchId_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CoveringFromDate /&gt;](InformationAsset_CoveringFromDate_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;CoveringToDate /&gt;](InformationAsset_CoveringToDate_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;LiveFlag /&gt;](InformationAsset_LiveFlag_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Digitized /&gt;](InformationAsset_Digitized_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;ReplicaIdentities /&gt;](InformationAsset_ReplicaIdentities_Branch_A)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Tag Element /&gt;](InformationAsset_Tag_Branch_A) &lt;!-- Never Produced --&gt;<br/>
&lt;/InformationAsset&gt;


## Sample Result XML

The following is a small / example of a produced InformationAsset block.

```XML
<InformationAsset>
  <IAID>883dc485-4e20-46e0-b79a-57779e7957e0</IAID>
  <SourceLevelId>6</SourceLevelId>
    
  <ParentIAID>71937a58-8f72-47f4-a6e2-35b7b31c0b8c</ParentIAID>
  <Reference>FCO 37/TQM/Z</Reference>
  <CatalogueId>0</CatalogueId>
  <LegalStatus>Public Record(s)</LegalStatus>
  <Title>FS</Title>
  <CoveringDates>2021 Dec 15</CoveringDates>
  <PhysicalDescriptionExtent>1</PhysicalDescriptionExtent>
  <PhysicalDescriptionForm>digital record</PhysicalDescriptionForm>
  <HeldBy>
    <HeldBy>
      <Corporate_Body_Name_Text>The National Archives, Kew</Corporate_Body_Name_Text>
    </HeldBy>
  </HeldBy>
  <ClosureType>A</ClosureType>
  <ClosureCode>0</ClosureCode>
  <RecordOpeningDate>20221205</RecordOpeningDate>
  <ClosureStatus>O</ClosureStatus>
  <ScopeContent>
    <Description/>
  </ScopeContent>
  <Arrangement>This born digital record was arranged under the following file structure: </Arrangement>
  <BatchId>FCO37Y21HB002</BatchId>
  <CoveringFromDate>20211215</CoveringFromDate>
  <CoveringToDate>20211215</CoveringToDate>
  <LiveFlag>0</LiveFlag>
  <Digitized>true</Digitized>
</InformationAsset>
```