# Configuration

## Schema File

- **Defines details of the entities and attributes that are to be extracted.**  
  XML document defining the entities and attributes that are extracted from the CRM Instance.  This schema can be constructed using the Configuration Migration tool in the XRM SDK.

## Export Config
- **Defines details of the run parameters for the Export.**  
  JSON document 

- **_CrmMigrationToolSchemaPaths_**   Name and Location of the Schema file to be used.

- **_CrmMigrationToolSchemaFilters_** Definition of ?????.

- **_PageSize_**                      Defines the number of records to be read in a single page.

- **_BatchSize_**                     Defines the number of records each export file can contain.

- **_TopCount_**                      Upper limit on the number of records that are exported.

- **_OnlyActiveRecords_**             Restricts the export based on records status.

- **_JsonFolderPath_**                Defines the folder that holds the exported files.

- **_OneEntityPerBatch_**             Manages the ?????

- **_FilePrefix_**                    Defines the common prefix for all exported files

- **_SeperateFilesPerEntity_**        Forces the export files to contain only one CRM entity.

- **_LookupMapping_**                 ??????

## Import Config
- **Defines details of the run parameters for the Export.**  
  JSON document 

- **_IgnoreStatuses_**                Defines the folder that holds the exported files.

- **_IgnoreSystemFields_**             Manages the ?????

- **_MigrationConfig_**                    Defines the common prefix for all exported files

- **_SaveBatchSize_**                Forces the export files to contain only one CRM entity.

- **_JsonFolderPath_**                    Defines the common prefix for all exported files

- **_FilePrefix_**                    Defines the common prefix for all exported files

- **_DeactivateAllProcesses_**        Forces the export files to contain only one CRM entity.

- **_PassOneReferences_**                 ??????