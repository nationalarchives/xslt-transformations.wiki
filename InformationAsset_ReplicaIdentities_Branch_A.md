## ReplicaIdentities Element (via xip-to-bia-v4-a.xslt)

Quite a degree of logic goes into producing a `ReplicaIdentities` element,
which is detailed here.

### Navigation Logic to produce a ReplicaIdentities structure 

1. For the `DeliverableUnit` we are processing, get the `DeliverableUnitRef`
   value, let's refer to this as `$DeliverableUnitRef`

2. Find a `Manifestation` element at XPath `/XIP/DeliverableUnits/Manifestation`
   which has a `DeliverableUnitRef` value equal to `$DeliverableUnitRef`

3. From that `Manifestation` element, we obtain it's `ManifestationFile/FileRef`
   value, let's call that `$ManifestationFileRef`

4. Find a `File` element at XPath `/XIP/Files/File` which happens
   to have a `FileRef` element equal to `$ManifestationFileRef`
   **AND** a `Directory` element equal to `false`

5. Providing we successfully navigated all prior 4 steps and found at least
   one suitable `File` element, we take the `ManifestationRef` element value
   from the `Manifestation` element we found at point 2 and we use this
   value when producing the `ReplicaIdentities` structure. 

### Sample Source XIP Input

Follow the logic outlined above, using the following sample source XIP
input XML as a guide, to see how the following sample `ReplicaIdentities`
output structure is produced

```XML
<XIP xmlns="http://www.tessella.com/XIP/v4">
    
  <DeliverableUnits>

    <DeliverableUnit>
      <!-- See Point 1, Above -->
      <DeliverableUnitRef>883dc485-4e20-46e0-b79a-57779e7957e0</DeliverableUnitRef>
    </DeliverableUnit>

    <Manifestation>
      <!-- See Point 2, Above -->
      <DeliverableUnitRef>883dc485-4e20-46e0-b79a-57779e7957e0</DeliverableUnitRef>

      <!-- See Point 5, Above -->
      <ManifestationRef>7ee73a25-9d3e-4537-9a89-2d612d44499f</ManifestationRef>

      <!-- See Point 3, Above -->
      <ManifestationFile>
        <FileRef>6779ff71-46ab-486a-a47b-1f8d22de0402</FileRef>
      </ManifestationFile>
    </Manifestation>

  </DeliverableUnits>

  <Files>
    <File>
      <!-- See Point 4, Above -->
      <FileRef>6779ff71-46ab-486a-a47b-1f8d22de0402</FileRef>
      <Directory>false</Directory>
    </File>
  </Files>

</XIP>
```

### Sample Result ReplicaIdentities Output Structure

```XML
<ReplicaIdentities>
  <ReplicaIdentity>
    <!-- See Point 5, Above -->
    <ReplicaId>7ee73a25-9d3e-4537-9a89-2d612d44499f</ReplicaId>
  </ReplicaIdentity>
</ReplicaIdentities>
```
