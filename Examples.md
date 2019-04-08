# Examples

## Example 1

The is a simple example of the configuration files for active Contacts.

1. **Schema File**  

		```xml
		   <entities >
		      <entity name="businessunit" displayname="Business Unit" etc="10" primaryidfield="businessunitid" primarynamefield="name" disableplugins="false">
		         <fields>
		            <field displayname="Parent Business" name="parentbusinessunitid" type="entityreference" primaryKey="false" lookupType="businessunit" customfield="false" />
		            <field displayname="Description" name="description" type="memo" primaryKey="false" customfield="false" />
		            <field displayname="Name" name="name" type="string" primaryKey="false" customfield="false" />
		            <field displayname="Business Unit" name="businessunitid" type="guid" primaryKey="true" customfield="false" />
		         </fields>
		         <relationships />
		      </entity>
		   </entities>
		```

2. **Export Config**  

		```json
		   {
		      "CrmMigrationToolSchemaPaths": [
		         "ConfigDataSchema.xml"
		      ],
		      "CrmMigrationToolSchemaFilters": {
		         "businessunit": "<filter type=\"and\"><condition attribute=\"parentbusinessunitid\" operator=\"not-null\" /></filter>",
		         "team": "<filter type=\"and\"><condition attribute=\"teamtype\" value=\"0\" operator=\"eq\"/><condition attribute=\"businessunitid\" value=\"{932ECBF3-5031-E911-A978-0022480149C2}\" operator=\"eq\" uitype=\"businessunit\" uiname=\"Developer Services\"/></filter>\n",
		         "subject": "<filter type=\"and\"><condition attribute=\"title\" operator=\"neq\" value=\"Default Subject\" /></filter>",
		         "queue": "<filter type=\"and\"><condition attribute=\"name\" value=\"&lt;%\" operator=\"not-like\"/></filter>"
		      },
		     "PageSize": 1000,
		     "BatchSize": 1000,
		     "TopCount": 10000,
		     "OnlyActiveRecords": false,
		     "JsonFolderPath": "Extract",
		     "OneEntityPerBatch": true,
		     "FilePrefix": "EX0.1",
		     "SeperateFilesPerEntity": true,
		     "LookupMapping": {}
		   }
		```

3. **Import Config**  

		```json
		   {
		     "IgnoreStatuses": false,
		     "IgnoreSystemFields": true,
		     "MigrationConfig": {
		       "ApplyAliasMapping": true,
		       "SourceRootBUName": "Example1BU",
		       "Mappings": {}
		     },
		     "SaveBatchSize": 200,
		     "JsonFolderPath": "Extract",
		     "DeactivateAllProcesses": false,
		     "FilePrefix": "EX0.1",
		     "PassOneReferences": [
		       "businessunit",
		       "subject",
		       "uom",
		       "uomschedule",
		       "queue"
		     ]
		   }
		```





 

## Example 2

The installation of the Nuget package will modify the .csproj file to add tasks into the project build process. When the "Clean" command is run on the project, the `ExtractCrmCustomizations.ps1` powershell script will be executed using the configuration files that are mentioned on the [Setup page](https://github.com/Capgemini/msbuild-xrm-sourcecontrol/wiki/Setup) to connect to Dynamics and extract the solution files into the "Src" folder of the project.

## Example 3

The installation of the Nuget package will modify the .csproj file to add tasks into the project build process. When the "Clean" command is run on the project, the `ExtractCrmCustomizations.ps1` powershell script will be executed using the configuration files that are mentioned on the [Setup page](https://github.com/Capgemini/msbuild-xrm-sourcecontrol/wiki/Setup) to connect to Dynamics and extract the solution files into the "Src" folder of the project.

## Example 4

The installation of the Nuget package will modify the .csproj file to add tasks into the project build process. When the "Clean" command is run on the project, the `ExtractCrmCustomizations.ps1` powershell script will be executed using the configuration files that are mentioned on the [Setup page](https://github.com/Capgemini/msbuild-xrm-sourcecontrol/wiki/Setup) to connect to Dynamics and extract the solution files into the "Src" folder of the project.