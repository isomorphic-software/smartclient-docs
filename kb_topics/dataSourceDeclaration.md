# Creating DataSources

[← Back to API Index](../reference.md)

---

## KB Topic: Creating DataSources

### Description
DataSources can be specified in XML format, in which case the SmartClient server is used to load the DataSource, or DataSources can be programmatically created on the client.

Whether a DataSource is loaded via the SmartClient server or programmatically created client-side, identical requests will ultimately be submitted to the server. However, DataSources defined in XML are loaded and used by the SmartClient Server, enabling many features including synchronized client-server validation, request bundling, file upload, and optional automatic SQL/JPA/Hibernate connectivity (see the [Server Summary](iscServer.md#kb-topic-smartclient-server-summary) for details).

DataSources created on the client use the same style of creation as DataBound components:

```
    isc.DataSource.create({
        ID:"supplyItem",
        fields:[
            {name:"itemName", ... }
            ...
        ]
    });
 
```
Reference for all properties that can be set for DataSources, their fields and validators is given in the [DataSource](../classes/DataSource_1.md#class-datasource) class reference.

DataSources defined in XML declare fields, validators and other settings using XML tags:

```
     <DataSource ID="supplyItem">
         <fields>
             <field name="itemName" type="text" title="Item"/>
             <field name="SKU"      type="text" title="SKU">
                 <validators>
                     <validator type="integerRange" ... />
                 </validators>
             </field>
         </fields>
     </DataSource>
 
```
DataSources defined in XML are loaded by using the `DataSourceLoader` servlet provided by the SmartClient Server. This can be done as an ordinary HTML `<script>` tag as you application first loads:
```
     <SCRIPT SRC=isomorphic/DataSourceLoader?dataSource=supplyItem,employees,worldDS></SCRIPT>
 
```
.. or can be done on the fly via [DataSource.load](../classes/DataSource.md#classmethod-datasourceload).

Alternatively, in JSP environments, XML DataSources can be loaded via a special JSP tag supported by the SmartClient Server:

```
     <%@ taglib uri="http://www.smartclient.com/taglib" prefix="isomorphic" %>
     ...
     <SCRIPT>
     <isomorphic:loadDS ID="supplyItem"/>
     </SCRIPT>
 
```

When loading an XML DataSource, by default, the ISC Server will look for a file named ``<dataSourceId>`.ds.xml` in the `project.datasources` directory as configured in `[webroot]/WEB-INF/classes/server.properties` . By default this may be set to `/shared/ds` or `/WEB-INF/ds` under webroot.  
The location of this directory can be changed, or individual DataSources can be placed in arbitrary locations. For more information, see the documentation for [server.properties](server_properties.md#kb-topic-serverproperties-file)

The directory containing dataSource defintions should not be made publicly accessible via the webserver. DataSource configuration files can contain sensitive data that should only be read by the server. When loading a dataSource via the `loadDS` tag or by hitting the `DataSourceLoader` servlet such data will not be passed to the client.

What is withheld is a fixed set of server-only settings (SQL and table configuration, declarative security, server-side validator conditions and similar). Every other attribute is delivered to the client, including custom attributes not declared in [Component Schema](componentSchema.md#kb-topic-component-schema) - so a field declared as ``<field name="photo" type="imageFile" cropSource="portrait"/>`` can be read in client code as `dataSource.getField("photo").cropSource`. This is a supported way of attaching application-specific metadata to a DataSource or its fields. Note that:

*   custom attribute values arrive as Strings, since nothing declares their type
*   a field the user may not view ([canView](../classes/DataSourceField.md#attr-datasourcefieldcanview):false, including via [DataSourceField.viewRequires](../classes/DataSourceField.md#attr-datasourcefieldviewrequires)) is delivered with only its name, so its custom attributes are withheld too, except on [clientOnly](../classes/DataSource_1.md#attr-datasourceclientonly) DataSources
*   a custom attribute whose name matches a framework property will be interpreted as that property, now or in a future release - prefix custom names with something specific to your application to avoid collisions

XML DataSources can also be generated on the fly in case the entire DataSource or portions of it are based on dynamic data. See the server API com.isomorphic.DataSource.addDynamicDSGenerator().

### See Also

- [DataSource](../classes/DataSource_1.md#class-datasource)
- [loadDSTag](loadDSTag.md#kb-topic-isomorphicloadds)

---
