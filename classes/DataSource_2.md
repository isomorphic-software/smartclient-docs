# DataSource Documentation (Part 2 of 2)

[← Back to API Index](../reference.md)

---

## Method: DataSource.performCustomOperation

### Description
Invoke an operation declared with [OperationBinding.operationType](OperationBinding.md#attr-operationbindingoperationtype) "custom".

**This is a rarely used API.** If the operation you are performing can be thought of as one of the standard "CRUD" [operation types](../reference_2.md#type-dsoperationtype), declare it with a CRUD operationType. For example, if your operation updates a record, declare it with operationType "update" and invoke it via [DataSource.updateData](DataSource_1.md#method-datasourceupdatedata) - this will cause [cache sync](ResultSet.md#class-resultset) to work correctly.

In particular:

*   do not use this API just because you need to add additional server-side logic to a CRUD operation ([DMI](DMI.md#class-dmi) allows this)
*   do not use this API to implement variants of core CRUD operations ([DSRequest.operationId](DSRequest.md#attr-dsrequestoperationid) is the correct way to do this)
*   do not use this API just because an operation affects more than one record. Most kinds of multi-record operations should use [queuing](RPCManager.md#classmethod-rpcmanagerstartqueue). However, a custom operation _is_ appropriate for genuine "batch" updates, as opposed to just a number of ordinary updates by primaryKey - see [OperationBinding.allowMultiUpdate](OperationBinding.md#attr-operationbindingallowmultiupdate)
*   do not use this API just because you are calling a stored procedure in SQL - if the stored procedure performs some kind of CRUD operation on the records of this DataSource, use a standard CRUD operationType

Instead, the specific purpose of this API is to bypass all checks and side effects that normally occur for CRUD operations, for example, that a "fetch" requires valid Criteria or that an "update" or "remove" operation contains a valid primary key, or that an "add" operation returns the newly added record. `performCustomOperation` allows you to pass an arbitrary Record to the server, act on it with custom code, and return arbitray results or even no results.

The "data" parameter becomes [dsRequest.data](DSRequest.md#attr-dsrequestdata). With the SmartClient Server Framework, the data is accessible server-side via DSRequest.getValues() and in [Velocity templates](../kb_topics/velocitySupport.md#kb-topic-velocity-context-variables) (such as `<customSQL>`) as $values.

Note that with SQLDataSource, `performCustomOperation` must be used if you plan to have a `<customSQL>` tag in your operationBinding that will execute SQL operations other than SELECT, UPDATE, INSERT, DELETE (such as creating a new table). By declaring [OperationBinding.operationType](OperationBinding.md#attr-operationbindingoperationtype) "custom" in your .ds.xml file, all checks related to normal CRUD operations will be skipped and your `<customSQL>` can do arbitrary things.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| operationId | [String](#type-string) | false | — | the operation ID |
| data | [Record Properties](#type-record-properties) | true | — | data to pass to the server. |
| callback | [DSCallback](../reference_2.md#type-dscallback) | true | — | callback to invoke on completion |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | additional properties to set on the DSRequest that will be issued |

### Groups

- operations

---
## Method: DataSource.getCriteriaJSONSchema

### Description
Returns a JSON Schema for an [AdvancedCriteria](../reference.md#object-advancedcriteria) against this DataSource. This is the JSON-Schema flavor of [DataSource.getCriteriaSchema](DataSource_1.md#method-datasourcegetcriteriaschema): it delegates to the existing method to obtain the criteria DataSource, then serializes it via [DataSource.asJSONSchema](DataSource_1.md#method-datasourceasjsonschema), augmenting the `fieldName` / `valuePath` enums with any cross-DS paths exposed by [jSONSchemaSettings.relatedDataSources](#jsonschemasettingsrelateddatasources).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| settings | [JSONSchemaSettings](#type-jsonschemasettings) | true | — | Optional settings. |

### Returns

`[Object](../reference_2.md#type-object)|[String](#type-string)` — JSON Schema.

---
## Method: DataSource.getPrimaryKeyFieldNames

### Description
Returns a list of the names of this DataSource's [primaryKey](DataSourceField.md#attr-datasourcefieldprimarykey) fields.

### Returns

`[Array of String](#type-array-of-string)` — The list of the names of this datasource's primaryKey fields

### See Also

- [DataSource.getPrimaryKeyFields](#method-datasourcegetprimarykeyfields)

---
## Method: DataSource.hasCustomTypeOperators

### Description
Returns true if the operator list for the passed type has been customized via a call to [DataSource.setTypeOperators](DataSource_1.md#method-datasourcesettypeoperators).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| typeName | [String](#type-string)|[FieldType](../reference_2.md#type-fieldtype) | false | — | — |

### Groups

- advancedFilter

---
## Method: DataSource.removeFileVersion

### Description
Remove a particular file version stored in this DataSource. Any other versions of the file are left untouched.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| fileSpec | [FileSpec](#type-filespec)|[String](#type-string) | false | — | Either a FileSpec, or a String which will be parsed to determine the fileName, fileType and fileFormat. For instance, "employees.ds.xml" would be parsed as {fileName: "employees", fileType: "ds", fileFormat: "xml"}. If fileType and fileFormat are not provided, will return the first file with the specified fileName. |
| version | [Date](#type-date) | false | — | A version timestamp. This must exactly match the version timestamp recorded in the DataSource. You can obtain the list of versions for a given file with the [DataSource.listFileVersions](DataSource_1.md#method-datasourcelistfileversions) API. |
| callback | [DSCallback](../reference_2.md#type-dscallback) | true | — | Callback executed with the results. The `data` parameter is either a record representing the removed file version, or null to indicate an error. The record will have its `[fileName](DataSource_1.md#attr-datasourcefilenamefield)`, `[fileType](DataSource_1.md#attr-datasourcefiletypefield)`, `[fileFormat](DataSource_1.md#attr-datasourcefileformatfield)`, `[fileLastModified](DataSource_1.md#attr-datasourcefilelastmodifiedfield)`, and `[fileVersion](DataSource_1.md#attr-datasourcefileversionfield)` fields populated, but not the `[fileContents](DataSource_1.md#attr-datasourcefilecontentsfield)` field. You can examine `[dsResponse.status](DSResponse.md#attr-dsresponsestatus)` and `[dsResponse.data](DSResponse.md#attr-dsresponsedata)` for additional information about any error. |

### Groups

- fileSource

---
## Method: DataSource.getSummaryFunctionsJSONSchema

### Description
Returns a JSON Schema for a DSRequest `summaryFunctions` value against this DataSource — an object mapping field-path names to [SummaryFunction](../reference_2.md#type-summaryfunction) values (or arrays of SummaryFunctions).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| settings | [JSONSchemaSettings](#type-jsonschemasettings) | true | — | Optional settings. |

### Returns

`[Object](../reference_2.md#type-object)|[String](#type-string)` — JSON Schema.

---
## Method: DataSource.isJoinDataSource

### Description
Whether this DataSource looks like the _join_ DataSource of a true many-to-many relation, as described under [dataSourceRelations](../kb_topics/dataSourceRelations.md#kb-topic-relations): it holds the keys of the records it relates and nothing else.

A DataSource is a join DataSource when all of these are true:

*   it references two or more _relation ends_ through foreignKey fields that are not [hidden](DataSourceField.md#attr-datasourcefieldhidden) and not [multiple](DataSourceField.md#attr-datasourcefieldmultiple). Several fields referencing different fields of one DataSource are a single end (a composite key); several referencing the same field of one DataSource are separate ends, so a many-to-many relation of a DataSource with itself (for example, related products) qualifies.
*   it has no content fields, in the sense defined by [DataSource.isLookupDataSource](DataSource_1.md#method-datasourceislookupdatasource): a DataSource that also records, for example, a price or a quantity per pair is two many-to-one relations, not a many-to-many relation.
*   if its primary key has several fields, every one of them is a foreignKey. A single primary key field that is not a foreignKey is a generated key and is allowed, but one of several (such as a phone number keyed together with a person) is data.

The result depends only on this DataSource's own field definitions.

### Returns

`[boolean](../reference.md#type-boolean)` — true if this DataSource is a many-to-many join DataSource

### Groups

- dataSourceRelations

---
## Method: DataSource.getPrimaryKeyField

### Description
Returns a pointer to the primaryKey field for this DataSource. If this dataSource has a composite primary key (ie, multiple primaryKey fields), returns just the first primaryKey field.

### Returns

`[DataSourceField](#type-datasourcefield)` — primary key field object

### See Also

- [DataSource.getPrimaryKeyFields](#method-datasourcegetprimarykeyfields)

---
## Method: DataSource.getShortestPathToRelation

### Description
Returns the path having the shortest distance between this and the given targetDS. In case of a tie, only the first as determined by depth-first search is returned.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| targetDS | [String](#type-string)|[DataSource](#type-datasource) | false | — | The DataSource at the relationship's other end. |

### Returns

`[RelationPath](#type-relationpath)` — The path having the least number of 1:M relationships from this to the given targetDS.

---
## Method: DataSource.compareCriteria

### Description
Given two sets of criteria, determine whether they are equivalent, the new criteria is guaranteed more restrictive, or the new criteria is not guaranteed more restrictive, returning 0, 1 or -1 respectively.

Comparisons between [AdvancedCriteria](../reference.md#object-advancedcriteria) are made via recursively calling [Operator.compareCriteria](Operator.md#method-operatorcomparecriteria) for all criteria involved.

For simple [Criteria](../reference_2.md#type-criteria), by default ([CriteriaPolicy](../reference_2.md#type-criteriapolicy):"dropOnShortening"), returns:

*   \-1 if the new criteria has fewer properties than the old criteria (indicating that it isn't more restrictive)
*   \-1 if the value for any property in the old criteria is an array and 1) the value for the same property in the new criteria isn't an array, or 2) is an array but of different length, or 3) the arrays do not contain the exact same set of objects (order can be different)
*   \-1 if the value for any given property in the old criteria is not an array, and the the value for the same property property in the new criteria is different
*   \-1 if both values for a given property are strings and the new criteria value doesn't contain the old criteria value
*   1 if none of the above are true and, for at least one of the properties, the respective criteria values are both strings, and the old criteria value is a substring of, and is shorter than, the new criteria value
*   0 otherwise (indicating the sets of criteria are equivalent)

For ([CriteriaPolicy](../reference_2.md#type-criteriapolicy):"dropOnChange"), returns:

*   \-1 if the two sets of criteria have a different number of properties
*   \-1 if the value for any property in the old criteria is an array and 1) the value for the same property in the new criteria isn't an array, or 2) is an array but of different length, or 3) the arrays do not contain the exact same set of objects (order can be different)
*   \-1 if the value for any given property in the old criteria is not an array, and the the value for the same property in the new criteria is different
*   0 otherwise (indicating the sets of criteria are equivalent)

This method is called by [ResultSet.compareCriteria](ResultSet.md#method-resultsetcomparecriteria) to determine whether a change in criteria should cause the cache to be invalidated. You may want to override this method in order to mimic the filtering behavior that your server performs.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newCriteria | [Criteria](../reference_2.md#type-criteria) | false | — | new filter criteria |
| oldCriteria | [Criteria](../reference_2.md#type-criteria) | false | — | previous filter criteria |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | dataSource request properties |
| policy | [String](#type-string) | true | — | overrides [CriteriaPolicy](../reference_2.md#type-criteriapolicy) |

### Returns

`[Number](#type-number)` — 0 if the filters are equivalent, 1 if newCriteria is guaranteed more restrictive, and -1 if newCriteria is not guaranteed more restrictive

### See Also

- [CriteriaPolicy](../reference_2.md#type-criteriapolicy)

---
## Method: DataSource.getTypeOperators

### Description
Get the list of [OperatorId](../reference.md#type-operatorid)s available on this DataSource for the given [FieldType](../reference_2.md#type-fieldtype).

If [DataSource.setTypeOperators](DataSource_1.md#method-datasourcesettypeoperators) has been called for this DataSource and FieldType, returns that list, otherwise, returns the set of valid operators for the [FieldType](../reference_2.md#type-fieldtype) as specified by [SimpleType.validOperators](SimpleType.md#attr-simpletypevalidoperators), otherwise, the system-wide set of valid operators for the type as registered via [DataSource.addSearchOperator](DataSource.md#classmethod-datasourceaddsearchoperator).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| typeName | [FieldType](../reference_2.md#type-fieldtype)|[String](#type-string) | true | — | Defaults to "text" if not passed. |

### Returns

`[Array of OperatorId](#type-array-of-operatorid)` — available Operators

### Groups

- advancedFilter

---
## Method: DataSource.getField

### Description
Return the field definition object.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| fieldName | [FieldName](../reference.md#type-fieldname) | false | — | Name of the field to retrieve |

### Returns

`[DataSourceField](#type-datasourcefield)` — field object

---
## Method: DataSource.listFiles

### Description
Get a list of files from the DataSource. Note, if [automatic file versioning](DataSource_1.md#attr-datasourcefileversionfield) is switched on for the dataSource, the resulting list contains only the most recent version of each file.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| criteria | [Criteria](../reference_2.md#type-criteria) | false | — | Criteria to apply. References to `fileName`, `fileType` and `fileFormat` fields will be translated to the native field names configured for this DataSource. |
| callback | [DSCallback](../reference_2.md#type-dscallback) | false | — | Callback executed with the results. The `data` parameter is either an array of records, or null to indicate an error. The records will have the `[fileName](DataSource_1.md#attr-datasourcefilenamefield)`, `[fileType](DataSource_1.md#attr-datasourcefiletypefield)`, `[fileFormat](DataSource_1.md#attr-datasourcefileformatfield)`, `[fileLastModified](DataSource_1.md#attr-datasourcefilelastmodifiedfield)`, and `[fileVersion](DataSource_1.md#attr-datasourcefileversionfield)` fields populated, but not the `[fileContents](DataSource_1.md#attr-datasourcefilecontentsfield)` field. (You can use [getFile()](DataSource_1.md#method-datasourcegetfile) to get the `fileContents`). You can examine `[dsResponse.status](DSResponse.md#attr-dsresponsestatus)` and `[dsResponse.data](DSResponse.md#attr-dsresponsedata)` for additional information about any error. |

### Groups

- fileSource

### See Also

- [DataSource.listFileVersions](DataSource_1.md#method-datasourcelistfileversions)

---
## Method: DataSource.isAdvancedCriteria

### Description
Instance method that calls [DataSource.isAdvancedCriteria](DataSource.md#classmethod-datasourceisadvancedcriteria), passing this DataSource for enhanced heuristic detection. When a DataSource is available, `fieldName`\-only criteria are recognized as AdvancedCriteria shorthand if the fieldName is a valid field on this DataSource.

See [DataSource.isAdvancedCriteria](DataSource.md#classmethod-datasourceisadvancedcriteria) for full documentation of the heuristics used to detect AdvancedCriteria format.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| criteria | [Criteria](../reference_2.md#type-criteria) | false | — | the criteria object to examine |

### Returns

`[Boolean](#type-boolean)` — true if the criteria is AdvancedCriteria, false otherwise

---
## Method: DataSource.getFetchDataURL

### Description
Returns a URL to DataSource fetch operation. This API is intended to return media such as images or videos to the browser.

Note that because the entirety of the request is encoded in the URL, there is an inherent limitation on the amount of data that you can send viat he criteria argument to the server. The actual length depends on your server configuration and other factors such as the size of cookies (if any) being sent to the server and other HTTP headers in use. Conservatively, assume that you have about 2 kilobytes to work with.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| criteria | [Criteria](../reference_2.md#type-criteria) | false | — | Criteria to be sent to server. |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | additional properties to set on the DSRequest that will be issued |

### Returns

`[String](#type-string)` — a URL that targets the specified fetch operation.

---
## Method: DataSource.getTextMatchStyleJSONSchema

### Description
Returns a JSON Schema for a DSRequest `textMatchStyle` value. This is a fixed enum and does not depend on DataSource shape, but is exposed as an instance method for uniform access alongside the other DSRequest sub-schemas.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| settings | [JSONSchemaSettings](#type-jsonschemasettings) | true | — | Optional settings. |

### Returns

`[Object](../reference_2.md#type-object)|[String](#type-string)` — JSON Schema.

---
## Method: DataSource.getAllPathsToRelation

### Description
Returns all known paths between this and the given targetDS.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| targetDS | [String](#type-string)|[DataSource](#type-datasource) | false | — | The DataSource at the relationship's other end. |

### Returns

`[RelationPath](#type-relationpath)` — Array ofAll known paths between this and the given targetDS.

---
## Method: DataSource.getFileURL

### Description
Returns a direct URL to access a file stored in a field of type:"binary".

This URL can be used as the "src" attribute of an Img widget or `<img>` tag (if the file is an image), or can be used in an ordinary HTML link (`<a>` tag) to download the file. However, for the latter use case, see also [DataSource.downloadFile](#method-datasourcedownloadfile) and [DataSource.viewFile](DataSource_1.md#method-datasourceviewfile).

The URL returned is not to a static file on disk, rather, the returned URL essentially encodes a DSRequest as URL parameters, in a format understood by the IDACall servlet that comes with the Server Framework.

Hence, this URL will dynamically retrieve whatever file is currently stored in the binary field via executing a normal DSRequest server side. The request will run through normal security checks, so if your application requires authentication, the user must have a valid session and be authorized to access the binary field.

Note that if this method is called for a record with no associated file, the returned URL may not be functional. By default when dataSources encounter a [binary type fields](../reference_2.md#type-fieldtype), an additional field, ``<fieldName>`_filename`, is generated to store the filename for the binary field value. If this field is present in the data source but has no value for this record, developers can assume they're working with a record with no stored file. If this field is not present in some custom dataSource configuration, or the record is not loaded on the client, an additional server transaction may be required to determine whether the record has an associated file before calling this method to retrieve a download URL.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| data | [Record](#type-record)|[PKValue](#type-pkvalue) | false | — | Record containing at least the primary key field, or just the value of the primary key field. |
| fieldName | [FieldName](../reference.md#type-fieldname) | true | — | Optional name of the binary field containing the file. If not provided, the first binary field is used. |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | Additional properties to set on the DSRequest that will be issued. |

### Returns

`[String](#type-string)` — a URL to directly access the stored file

---
## Method: DataSource.recordsAsText

### Description
Converts a list of Records to simple text formats with a Record per line and values separated by a configurable separator, including both tab-separated-values and comma-separated-values (aka CSV).

In addition to the `settings` parameter for this method, [DataSourceField.exportForceText](DataSourceField.md#attr-datasourcefieldexportforcetext) can be set.

If two or more different text exports are needed for the same DataSource creating a conflict for any DataSourceField setting, [DataSource.inheritsFrom](DataSource_1.md#attr-datasourceinheritsfrom) can be used to create a child DataSource where these settings can be changed without recapitulating all field definitions.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| records | [Array of Record](#type-array-of-record) | false | — | records to convert |
| settings | [TextExportSettings Properties](#type-textexportsettings-properties) | true | — | settings for the export |

### Returns

`[String](#type-string)` — records as CSV/TSV (separator can be specified)

---
## Method: DataSource.fetchRecord

### Description
Fetch a single record from the DataSource by [primary key](DataSourceField.md#attr-datasourcefieldprimarykey). This simply calls [DataSource.fetchData](DataSource_1.md#method-datasourcefetchdata) after creating [Criteria](../reference_2.md#type-criteria) that contain the primary key field and value.

If you call this method on a DataSource with a composite primary key - ie, one with multiple primaryKey fields - this method returns the first record where the first defined primary field matches the supplied pkValue; this may or may not be meaningful, depending on your use case. Generally, for DataSources with composite keys, it makes more sense to use `fetchData()` directly, rather than this convenience method.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| pkValue | [Any](#type-any) | false | — | value for the field marked [primaryKey](DataSourceField.md#attr-datasourcefieldprimarykey):true in this DataSource (or the first field so marked if there is more than one) |
| callback | [DSCallback](../reference_2.md#type-dscallback) | true | — | callback to invoke on completion |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | additional properties to set on the DSRequest that will be issued |

---
## Method: DataSource.discardQueuedChanges

### Description
Removes queued requests from [DataSource.pendingChanges](DataSource_1.md#attr-datasourcependingchanges) without sending them to the server.

Accepts standard [Criteria](../reference_2.md#type-criteria) or [AdvancedCriteria](../reference.md#object-advancedcriteria) to filter which requests to discard, matched against DSRequest fields. Common filters:

```
 // Discard all
 ds.discardQueuedChanges();

 // Discard by operation type
 ds.discardQueuedChanges({ operationType: "add" });

 // Discard specific request
 ds.discardQueuedChanges({ requestId: "employees_request47" });

 // Discard requests older than a date
 ds.discardQueuedChanges({
     _constructor: "AdvancedCriteria",
     fieldName: "clientTimestamp",
     operator: "lessThan",
     value: cutoffDate
 });
 
```

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| criteria | [Criteria](../reference_2.md#type-criteria)|[AdvancedCriteria](#type-advancedcriteria) | true | — | Optional filter for which requests to discard |

### Returns

`[int](../reference.md#type-int)` — Number of requests discarded

### See Also

- [DataSource.pendingChanges](DataSource_1.md#attr-datasourcependingchanges)

---
## Method: DataSource.getSortByJSONSchema

### Description
Returns a JSON Schema for a DSRequest `sortBy` value against this DataSource. The schema allows any of the three documented forms: a single field-path string, an array of field-path strings, or an array of [SortSpecifier](../reference_2.md#object-sortspecifier) objects.

Field references include dotted FK-graph paths out to [jSONSchemaSettings.fkDepth](#jsonschemasettingsfkdepth) (default 2), so an Order DataSource with a `customerId` foreign key will accept `"customerId.name"` as a sort property.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| settings | [JSONSchemaSettings](#type-jsonschemasettings) | true | — | Optional settings. |

### Returns

`[Object](../reference_2.md#type-object)|[String](#type-string)` — JSON Schema object (or string if [JSONSchemaSettings.asString](JSONSchemaSettings.md#attr-jsonschemasettingsasstring)).

---
## Method: DataSource.supportsAdvancedCriteria

### Description
Do fetch and filter operations on this dataSource support being passed [AdvancedCriteria](../reference.md#object-advancedcriteria)?

For a DataSource to support being passed AdvancedCriteria, it must be [clientOnly:true](DataSource_1.md#attr-datasourceclientonly) or [cacheAllData:true](DataSource_1.md#attr-datasourcecachealldata), or have server side logic which can process AdvancedCriteria objects passed from the client.

AdvancedCriteria are supported on the server for standard [SQL](../kb_topics/sqlDataSource.md#kb-topic-sql-datasources), [Hibernate](../kb_topics/hibernateIntegration.md#kb-topic-integration-with-hibernate) and [JPA](../kb_topics/jpaIntegration.md#kb-topic-integration-with-jpa) DataSources in SmartClient Enterprise or Power editions (not supported in SmartClient Pro).

The framework assumes that custom dataSources support AdvancedCriteria; if you have a a custom DataSource implementation that does not support AdvancedCriteria, you can set the [DataSource.allowAdvancedCriteria](DataSource_1.md#attr-datasourceallowadvancedcriteria) property to false.

### Returns

`[Boolean](#type-boolean)` — true if this dataSource supports being passed AdvancedCriteria in fetch and filter type operations, false otherwise.

---
## Method: DataSource.getDisplayValue

### Description
Given a fieldName and a dataValue, apply any [DataSourceField.valueMap](DataSourceField.md#attr-datasourcefieldvaluemap) for the field and return the display value for the field

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| fieldName | [FieldName](../reference.md#type-fieldname) | false | — | name of the field to retrieve a value for |
| value | [Any](#type-any) | false | — | data value for the field |

### Returns

`[Any](#type-any)` — display value for the field

---
## Method: DataSource.isCalculated

### Description
Does the specified field have its value dynamically calculated via [DataSourceField.formula](DataSourceField.md#attr-datasourcefieldformula) or other similar attributes?

This method will return true for fields with the following attributes:

*   [DataSourceField.formula](DataSourceField.md#attr-datasourcefieldformula)
*   [DataSourceField.template](DataSourceField.md#attr-datasourcefieldtemplate)
*   [DataSourceField.customSelectExpression](DataSourceField.md#attr-datasourcefieldcustomselectexpression)

Or if the field has explicitly been marked as [calculated:true](DataSourceField.md#attr-datasourcefieldcalculated).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| field | [DataSourceField](#type-datasourcefield)|[String](#type-string) | false | — | Field or fieldName |

### Returns

`[boolean](../reference.md#type-boolean)` — true if this is a field with dynamically calculated values

---
## Method: DataSource.handleError

### Description
If you define this method on a DataSource, it will be called whenever the server returns a DSResponse with a status other than [RPCResponse.STATUS_SUCCESS](RPCResponse.md#classattr-rpcresponsestatus_success). You can use this hook to do DataSource-specific error handling. Unless you return `false` from this method, [RPCManager.handleError](RPCManager.md#classmethod-rpcmanagerhandleerror) will be called by SmartClient right after this method completes.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| response | [DSResponse](#type-dsresponse) | false | — | the DSResponse or DSResponse object returned from the server |
| request | [DSRequest](#type-dsrequest) | false | — | the DSRequest or DSRequest that was sent to the server |

### Returns

`[Boolean](#type-boolean)` — false to suppress [RPCManager.handleError](RPCManager.md#classmethod-rpcmanagerhandleerror)

### Groups

- errorHandling

### See Also

- [RPCManager.handleError](RPCManager.md#classmethod-rpcmanagerhandleerror)

**Flags**: A

---
## Method: DataSource.hasFile

### Description
Indicates whether a file exists in this DataSource.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| fileSpec | [FileSpec](#type-filespec)|[String](#type-string) | false | — | Either a FileSpec, or a String which will be parsed to determine the fileName, fileType and fileFormat. For instance, "employees.ds.xml" would be parsed as {fileName: "employees", fileType: "ds", fileFormat: "xml"}. If fileType or fileFormat are not provided, will indicate whether any file with the provided fileName exists. |
| callback | [HasFileCallback](#type-hasfilecallback) | false | — | [Callback](Callbacks.md#method-callbackshasfilecallback) executed with the results. The `data` parameter is a boolean indicating whether the file is present. You can examine `[dsResponse.status](DSResponse.md#attr-dsresponsestatus)` and `[dsResponse.data](DSResponse.md#attr-dsresponsedata)` for additional information about any error. |

### Groups

- fileSource

---
## Method: DataSource.convertRelativeDates

### Description
Takes all relative date values found anywhere within a Criteria / AdvancedCriteria object and converts them to concrete date values, returning the new criteria object.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| criteria | [Criteria](../reference_2.md#type-criteria) | false | — | criteria to convert |
| timezoneOffset | [String](#type-string) | true | — | optional timezone offset. Defaults to the current timezone |
| firstDayOfWeek | [Integer](../reference_2.md#type-integer) | true | — | first day of the week (zero is Sunday). Defaults to [DateChooser.firstDayOfWeek](DateChooser.md#attr-datechooserfirstdayofweek) |
| baseDate | [Date](#type-date) | true | — | base value for relative conversion - defaults to now |

### Returns

`[Criteria](../reference_2.md#type-criteria)` — new copy of the criteria with all relative dates converted

---
## Method: DataSource.addSearchOperator

### Description
Add a new search operator, only to this DataSource.

If an existing [Operator](../reference_2.md#object-operator) is passed, restricts the set of FieldTypes to which that operator can be applied in this DataSource.

See also [DataSource.addSearchOperator](DataSource.md#classmethod-datasourceaddsearchoperator) for adding operators to all DataSources.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| operator | [Operator](#type-operator) | false | — | definition of the operator to add |
| types | [Array of FieldType](#type-array-of-fieldtype) | true | — | types to which this operator applies |

### Groups

- advancedFilter

---
## Method: DataSource.invalidateCache

### Description
Drop the current dataSource cache. This has two effects:

*   For DataSources [DataSource.cacheAllData](DataSource_1.md#attr-datasourcecachealldata) or [clientOnly](DataSource_1.md#attr-datasourceclientonly), discard the current client-side cache data.
*   If `notify` is passed, cause all [data objects](ResultSet.md#class-resultset) associated with this dataSource to drop their caches. This occurs regardless of the dataSource type - and can be thought of as equivalent to processing a response with [DSResponse.invalidateCache](DSResponse.md#attr-dsresponseinvalidatecache) set.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| notify | [boolean](../reference.md#type-boolean) | true | — | Should data objects associated with this dataSource have their cache invalidated? |

### Groups

- clientData

---
## Method: DataSource.downloadFile

### Description
Download a file stored in a field of type:"binary" in a DataSource record.

This will trigger the browser's "Save As" dialog and allow the user to save the file associated with some record.

Note that if this method is called for a record with no associated file, the download URL may not be functional. By default when dataSources encounter a [binary type fields](../reference_2.md#type-fieldtype), an additional field, ``<fieldName>`_filename`, is generated to store the filename for the binary field value. If this field is present in the data source but has no value for this record, developers can assume they're working with a record with no stored file. If this field is not present in some custom dataSource configuration, or the record is not loaded on the client, an additional server transaction may be required to determine whether the record has an associated file before calling this method to download a file.

See the overview of [Binary Fields](../kb_topics/binaryFields.md#kb-topic-binary-fields) for more details.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| data | [Record](#type-record) | false | — | Record to download. Only required to have a value for the primary key field. |
| fieldName | [FieldName](../reference.md#type-fieldname) | true | — | Optional name of the binary field containing the file. If not provided, the first binary field is used. |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | Additional properties to set on the DSRequest that will be issued. |

---
## Method: DataSource.getClientOnlyDataSource

### Description
Produces a clientOnly "copy" of a particular subset of data from a normal DataSource, via calling fetchData() to fetch matching rows, and constructing a clientOnly DataSource that [DataSource.inheritsFrom](DataSource_1.md#attr-datasourceinheritsfrom) the original DataSource.

This clientOnly "copy" can be useful in situations where you want to allow a series of local changes without immediately committing to the server. See also [ListGrid.autoSaveEdits](ListGrid_1.md#attr-listgridautosaveedits) for more fine-grained tracking of edits (eg, special styling for uncommitted changes).

The new DataSource is returned via the "callback" argument. If [DataSource.cacheAllData](DataSource_1.md#attr-datasourcecachealldata) is enabled and [DataSource.hasAllData](DataSource_1.md#method-datasourcehasalldata) returns true, the new DataSource is synchronously returned as the result of the method. In this case, if a callback was passed, it also is executed synchronously.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| criteria | [Criteria](../reference_2.md#type-criteria) | false | — | The criteria for the clientOnly DS |
| callback | [ClientOnlyDataSourceCallback](#type-clientonlydatasourcecallback) | false | — | The callback to fire passing the clientOnly DS |
| requestProperties | [DSRequest Properties](#type-dsrequest-properties) | true | — | optional properties to pass through to the DSRequest |
| dataSourceProperties | [DataSource Properties](#type-datasource-properties) | true | — | optional properties to pass through to the clientOnly DS |

---
## Method: DataSource.supportsDynamicTreeJoins

### Description
This method returns true for dataSources that support both self-joins and [additionalOutputs](DSRequest.md#attr-dsrequestadditionaloutputs). A "self-join" is a relation from a dataSource back to itself - for example a relation between a worker and his manager, both of whom are Employees. DataSources that can handle self-joins are able to create and navigate these relations, which are mostly useful for tree-type structures.

Out of the box, only the built-in [SQL DataSource](../kb_topics/sqlDataSource.md#kb-topic-sql-datasources) implementation supports self-joins, and thus dynamic tree joins; neither [clientOnly](DataSource_1.md#attr-datasourceclientonly) nor the other server-side built-in DataSource implementations support them. If you create a custom DataSource implementation that can handle both of these features, you can set the [allowDynamicTreeJoins](DataSource_1.md#attr-datasourceallowdynamictreejoins) flag to true, which will cause supportsDynamicTreeJoins() to return true (and equally, you can set that flag explicitly to false to prevent the system from using dynamic tree joins for a given dataSource, even if it is able to use them)

This method is called by the automatic [ResultTree.keepParentsOnFilter](ResultTree.md#attr-resulttreekeepparentsonfilter) algorithm to decide if it is possible to use self-referencing `additionalOutputs` to improve efficiency, and possibly performance.

### Returns

`[Boolean](#type-boolean)` — true if this dataSource supports both `additionalOutputs` and self-joins, otherwise false

---
## Method: DataSource.isDiscriminatedComplexField

### Description
Returns true if `field` is marked with [DataSourceField.typeDiscriminator](DataSourceField.md#attr-datasourcefieldtypediscriminator) and its resolved type is complex (a DataSource relationship) rather than atomic - the condition under which schema-rendering callers such as [DataSource.asJSONSchema](DataSource_1.md#method-datasourceasjsonschema) (via [JSONSchemaSettings.omitDiscriminatedFields](JSONSchemaSettings.md#attr-jsonschemasettingsomitdiscriminatedfields)) omit the field until the named discriminator field's value is known.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| field | [DataSourceField](#type-datasourcefield) | false | — | field to test |

### Returns

`[Boolean](#type-boolean)` — true if the field should be omitted while discriminated-field omission is active

---
## Method: DataSource.getPrimaryKeyFields

### Description
Returns this DataSource's [primaryKey](DataSourceField.md#attr-datasourcefieldprimarykey) fields as a map of fieldName to field.

### Returns

`[Record](#type-record)` — Javascript object containing all this datasource's primaryKey fields, as a map of field name to field

### See Also

- [DataSource.getPrimaryKeyField](#method-datasourcegetprimarykeyfield)
- [DataSource.getPrimaryKeyFieldNames](#method-datasourcegetprimarykeyfieldnames)

---
## Method: DataSource.getTypeOperatorMap

### Description
Get the list of [Operator](../reference_2.md#object-operator)s available for this [FieldType](../reference_2.md#type-fieldtype), as a [ValueMap](../reference_2.md#type-valuemap) from [OperatorId](../reference.md#type-operatorid) to the [Operator.title](Operator.md#attr-operatortitle) specified for the [Operator](../reference_2.md#object-operator), or the corresponding property in [Operators](Operators.md#class-operators) if [Operator.titleProperty](Operator.md#attr-operatortitleproperty) is set.

This valueMap is suitable for use in a UI for building queries, similar to the [FilterBuilder](FilterBuilder.md#class-filterbuilder), and optionally omits operators marked [Operator.hidden](Operator.md#attr-operatorhidden) : true.

It is also possible to have this function return only operators of a given [OperatorValueType](../reference_2.md#type-operatorvaluetype), or everything except operators of that type. This is useful, for example, if you want to return all the logical operators (like "and"), or everything except the logical operators.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| type | [FieldType](../reference_2.md#type-fieldtype) | true | — | Type to obtain operator map for. Defaults to "text" if not passed. |
| includeHidden | [boolean](../reference.md#type-boolean) | true | — | whether to include Operators marked hidden:true |
| valueType | [OperatorValueType](../reference_2.md#type-operatorvaluetype) | true | — | If passed, returns only operators of this [OperatorValueType](../reference_2.md#type-operatorvaluetype) |
| omitValueType | [boolean](../reference.md#type-boolean) | true | — | If set, reverses the meaning of the `valueType` parameter, so operators of that [OperatorValueType](../reference_2.md#type-operatorvaluetype) are the only ones omitted |

### Returns

`[ValueMap](../reference_2.md#type-valuemap)` — mapping from [OperatorId](../reference.md#type-operatorid) to title, as described above

### Groups

- advancedFilter

### See Also

- [DataSource.getFieldOperatorMap](DataSource_1.md#method-datasourcegetfieldoperatormap)

---
## Method: DataSource.getLegalChildTags

### Description
For a DataSource that describes a DOM structure, the list of legal child elements that can be contained by the element described by this DataSource.

For a DataSource described by XML schema, this is the list of legal subelements **of complexType** (elements of simpleType become DataSourceFields with atomic type).

Note that currently, if an XML schema file contains ordering constraints, DataSources derived from XML Schema do not capture these constraints.

### Groups

- xmlSchema

---
## Method: DataSource.evaluateCriterion

### Description
Evaluate the given criterion with respect to the passed record.

Typically called by the [condition](Operator.md#method-operatorcondition) function of a custom [Operator](../reference_2.md#object-operator) to evaluate [sub-criteria](Criterion.md#attr-criterioncriteria).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| record | [Record](#type-record) | false | — | record to evaluate |
| criterion | [Criterion](#type-criterion) | false | — | criterion to use |

### Returns

`[boolean](../reference.md#type-boolean)` — whether the record meets the supplied [Criterion](../reference_2.md#object-criterion)

### Groups

- advancedFilter

---
