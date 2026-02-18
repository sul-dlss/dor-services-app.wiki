When cocina models changes and existing objects may become invalid, we need to migrate the cocina stored in DSA RepositoryObjectVersions. 
See the [README](https://github.com/sul-dlss/dor-services-app?tab=readme-ov-file#data-migrations--bulk-remediations) for the process of running a migration, which edits versions and optionally opens/closes versions and publishes them. 

* All RepositoryObjectVersions should be migrated when there is a change to properties outside `description`. 
   * For example, we need `access` to always be valid to protect dark objects. 
* All RepositoryObjectVersions that are the head_version must be migrated. 
* For RepositoryObjects that are open, the last_closed_version must also be migrated. This supports:
  * discarding drafts from H3
  * future Argo "discard draft" feature
  * accessioning clean-up

In the case of older, closed versions, remediating or migrating the cocina description can be excessively burdensome and in some cases, the correct new data may not be known. 
* In a case where an unmigrated, invalid version need to be viewed, Argo is being updated to be able to render the cocina as raw JSON. The description available in the Description button is being updated to render the JSON via cocina_display (with a fallback to raw JSON). 
* Older closed versions that are associated with a UserVersion (AKA public version) can still be withdrawn and later restored even if not migrated, since cocina_display should be able to render the JSON for previous versions. It is however possible that some now invalid data would not display on PURL. 

If a situation arises where an unmigrated and invalid older version description is unexpectedly needed, it may be [remediated manually](https://github.com/sul-dlss/dor-services-app/wiki/Remediating-cocina-data-that-fails-validation). 

In short, for `description` changes, it's required to migrate necessary versions; migrate all if reasonable. 


