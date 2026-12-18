# Validator Documentation

[← Back to API Index](../reference.md)

---

## Class: Validator

### Description
A validator describes a check that should be performed on a value the user is trying to save.

Validators are specified for DataSource fields via the [DataSourceField.validators](DataSourceField.md#attr-datasourcefieldvalidators) property and [are executed in the order in which they are defined](../reference.md#kb-topic-validatorexecution). Validators that need not be run on the server can also be specified for a specific [FormItem](FormItem.md#class-formitem) or [ListGridField](../reference_2.md#object-listgridfield).

SmartClient supports a powerful library of [ValidatorTypes](../reference.md#type-validatortype) which have identical behavior on both the client and the server.

Beyond this, custom validators can be defined on the client and custom validation logic added on the server. Note that the `regexp` and `mask` validator types are very flexible and can be used to perform virtually any kind of formatting check that doesn't involve some large external dataset.

Custom validators can be reused on the client by adding them to the global validator list, via the [Validator.addValidator](#classmethod-validatoraddvalidator) method.

### See Also

- [ValidatorType](../reference.md#type-validatortype)

---
## ClassAttr: Validator.notAFunction

### Description
Default error message to display when standard `isFunction` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notAColor

### Description
Default error message to display when standard `isColor` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.DISABLED

### Description
A declared value of the enum type [FieldAppearance](../reference_2.md#type-fieldappearance).

**Flags**: R

---
## ClassAttr: Validator.HIDDEN

### Description
A declared value of the enum type [FieldAppearance](../reference_2.md#type-fieldappearance).

**Flags**: R

---
## ClassAttr: Validator.mustBeUnique

### Description
Default error message to display when standard `isUnique` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeGreaterThan

### Description
Default error message to display when standard `integerRange` type validator returns false because the value passed in is less than the specified minimum.

This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeLaterThanTime

### Description
Default error message to display when standard `timeRange` type validator returns false because the time-portion of the date-value passed in is less than the specified minimum time.

This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notADecimal

### Description
Default error message to display when standard `isFloat` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeLaterThan

### Description
Default error message to display when standard `dateRange` type validator returns false because the value passed in is greater than the specified maximum date.

This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeEarlierThan

### Description
Default error message to display when standard `dateRange` type validator returns false because the value passed in is less than the specified maximum date. This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeLongerThan

### Description
Default error message to display when standard `lengthRange` type validator returns false because the value passed in has fewer than `validator.min` characters. This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.maxFileSizeExceeded

### Description
Default error message to display when the standard `maxFileSize` type validator returns `false`.

### Groups

- i18nMessages

**Flags**: IR

---
## ClassAttr: Validator.READONLY

### Description
A declared value of the enum type [FieldAppearance](../reference_2.md#type-fieldappearance).

**Flags**: R

---
## ClassAttr: Validator.requiredFile

### Description
Default error message to display for a required [UploadItem](UploadItem.md#class-uploaditem) or [FileItem](FileItem.md#class-fileitem) when no file is selected for upload or the selected file is empty.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notARelativeDate

### Description
Default error message to display when the standard `isRelativeDate` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notADate

### Description
Default error message to display when standard `isDate` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.requiredField

### Description
Default error message to display when validation fails for a field marked as required or with a standard `required` type validator. The message is also displayed for a field with a standard `requiredIf` type validator whose condition evaluates to true, because the field has no value.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeShorterThan

### Description
Default error message to display when standard `lengthRange` type validator returns false because the value passed in has more than `validator.max` characters. This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notADateOrRelativeDate

### Description
Default error message to display when the standard `isDateOrRelativeDate` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notATime

### Description
Default error message to display when standard `isTime` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeLessThan

### Description
Default error message to display when standard `integerRange` type validator returns false because the value passed in is greater than the specified maximum. This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notABoolean

### Description
Default error message to display when standard `isBoolean` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notAnInteger

### Description
Default error message to display when standard `isInteger` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeExactLength

### Description
Default error message to display when standard `lengthRange` type validator has `validator.max` and `validator.min` set to the same value, and returns false because the value passed is not the same length as these limits.  
This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notAString

### Description
Default error message to display when standard `isString` type validator returns false.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.mustBeEarlierThanTime

### Description
Default error message to display when standard `timeRange` type validator returns false because the time-portion of the date-value passed in is greater than the specified minimum time.

This is a dynamic string - text within `${...}` will be evaluated as JS code when the message is displayed, with `max` and `min` available as variables mapped to `validator.max` and `validator.min`.

### Groups

- i18nMessages

**Flags**: IRA

---
## ClassAttr: Validator.notOneOf

### Description
Default error message to display when standard `isOneOf` type validator is not passed.

### Groups

- i18nMessages

**Flags**: IRA

---
## Attr: Validator.caseSensitive

### Description
Applies only to the "isUnique" and "hasRelatedRecord" validators and controls whether the search for existing records is case sensitive or not.

**Flags**: IR

---
## Attr: Validator.passWhen

### Description
Defines validation purely via criteria: the record is valid when the criteria match. If the criteria do not match, the validator fails and returns [Validator.errorMessage](#attr-validatorerrormessage).

This is an alternative to [Validator.serverCondition](#attr-validatorservercondition) that uses declarative criteria instead of scripting. No [Validator.type](#attr-validatortype) is required — the criteria ARE the validation logic.

Supports the full [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria) syntax including references to the current user, operation type, and fields on related DataSources.

If the outermost criterion omits `fieldName` (and has no `criteria` sub-array), it defaults to the name of the field the validator is declared on. This allows a compact shorthand:

```
 <!-- equivalent to fieldName="status" -->
 <field name="status">
   <validators>
     <validator errorMessage="Must be Active">
       <passWhen operator="equals" value="Active"/>
     </validator>
   </validators>
 </field>
 
```
```
 <validator errorMessage="Status must be Pending or Active">
   <passWhen fieldName="status" operator="inSet">
     <value>
       <value>Pending</value>
       <value>Active</value>
     </value>
   </passWhen>
 </validator>
 
```

### See Also

- [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria)
- [Validator.failWhen](#attr-validatorfailwhen)
- [Validator.applyWhen](#attr-validatorapplywhen)

**Flags**: IRA

---
## Attr: Validator.errorMessage

### Description
Text to display if the value does not pass this validation check.

If unspecified, default error messages exist for all built-in validators, and a generic message will be used for a custom validator that is not passed.

Server-side this string evaluates in a Velocity context where the variables $value and $fieldName are available and refer to the supplied value and the field name, respectively. Note that if the validator is intended to run both on the client and server, you shouldn't use these velocity vars as they will not be expanded on the client and the user may then see raw uninterpolated strings.

**Flags**: IR

---
## Attr: Validator.roundToPrecision

### Description
For validators of type "floatPrecision", when set to true, a value with more decimal places than [Validator.precision](#attr-validatorprecision) will be rounded to the specified precision rather than failing validation.

### See Also

- [Validator.precision](#attr-validatorprecision)

**Flags**: IR

---
## Attr: Validator.validateOnChange

### Description
If true, validator will be validated when each item's "change" handler is fired as well as when the entire form is submitted or validated. If false, this validator will not fire on the item's "change" handler.

Note that this property can also be set at the form/grid or field level; If true at any level and not explicitly false on the validator, the validator will be fired on change - displaying errors and rejecting the change on validation failure.

**Flags**: IRW

---
## Attr: Validator.otherField

### Description
For validators of type [matchesField](../reference.md#type-validatortype), specifies the name of the other field whose value this field must match.

**Flags**: IR

---
## Attr: Validator.dependentFields

### Description
User-defined list of fields on which this validator depends. Primarily used for validators of type "custom" but can also be used to supplement [Validator.applyWhen](#attr-validatorapplywhen) criteria.

Note that for validators run on the server, fields required due to `dependentFields` but not present in the [DSRequest.data](DSRequest.md#attr-dsrequestdata) of an update because they haven't changed will be filled in from the server DataSource.

### See Also

- [Validator.applyWhen](#attr-validatorapplywhen)

**Flags**: IRA

---
## Attr: Validator.stopOnError

### Description
Indicates that if this validator is not passed, the user should not be allowed to exit the field - focus will be forced back into the field until the error is corrected.

This property defaults to [FormItem.stopOnError](FormItem.md#attr-formitemstoponerror) if unset.

Enabling this property also implies [FormItem.validateOnExit](FormItem.md#attr-formitemvalidateonexit) is automatically enabled. If this is a server-based validator, setting this property also implies that [FormItem.synchronousValidation](FormItem.md#attr-formitemsynchronousvalidation) is forced on.

**Flags**: IR

---
## Attr: Validator.applyWhen

### Description
Used to create a conditional validator based on [criteria](../reference_2.md#type-serverdynamiccriteria). The criteria defines when the validator applies — evaluated against the current record, [rule\\n context](Canvas_1.md#attr-canvasrulescope), and (when referencing related DataSources) locally cached data or the server. If the criteria match, the validator is processed; otherwise it is skipped and assumed valid.

To use an `applyWhen` criteria the form or grid must use a [DataSource](DataSource_1.md#class-datasource).

**NOTE:** `applyWhen` is not supported for "binary" fields.

#### Server and client use
Conditional validators are enforced both on the server and on the client-side when defined on a DataSource field as shown in the examples below. Note the `applyWhen` element is treated as a [Criterion](../reference_2.md#object-criterion).
```
 <!-- Conditional requirement: reason is required when
      the order is being cancelled -->
 <field name="reason" type="text">
   <validators>
     <validator type="required">
       <applyWhen fieldName="status" operator="equals"
                  value="Cancelled"/>
     </validator>
   </validators>
 </field>

 <!-- Shipped orders: shipDate must not be before
      orderDate -->
 <field name="shipDate" type="date">
   <validators>
     <validator
         errorMessage="Ship date cannot be before order date">
       <applyWhen fieldName="status" operator="equals"
                  value="Shipped"/>
       <passWhen fieldName="shipDate"
                 operator="greaterOrEqualField"
                 value="orderDate"/>
     </validator>
   </validators>
 </field>
 
```
The first example shows a conditional `required` validator using [shorthand\\n format](../kb_topics/xmlCriteriaShorthand.md#kb-topic-xmlcriteriashorthand). For conditionally required fields, prefer [DataSourceField.requiredWhen](DataSourceField.md#attr-datasourcefieldrequiredwhen) — it is simpler (no validator wrapper), enforced on both client and server, and supports the full [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria) syntax. Using `applyWhen` with `type:"required"` as shown here still works but introduces complexities around partial-record edits; see the discussion at the end of the [DataSourceField.required](DataSourceField.md#attr-datasourcefieldrequired) help topic.

Conditional validators can also be applied to [Component XML](../kb_topics/componentXML.md#kb-topic-component-xml) and to DynamicForm or ListGrid fields in JavaScript code as well.

#### Authentication, request context, and relational references
Because the type of `applyWhen` is [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria), the `fieldName` in criteria can also reference:

*   The current user and request context (`auth.*`, `context.*`) — see [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria) for which variables are available client-side vs. server-only
*   Fields on related DataSources via [dot notation](../reference_2.md#type-relationalreference), e.g. `Order.status`

See [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria) for the full syntax.

**Client-side deferral:** when validator criteria reference `auth.*` or `context.*` fields, the client cannot resolve these values directly and the validator is automatically deferred to server-side evaluation. The client skips the validator; the server evaluates the full criteria during the CRUD operation.

#### Security
On the server, `applyWhen` criteria are evaluated against the stored database record overlaid with submitted update values. Client-sent `oldValues` are never used, preventing spoofing attacks where a client fabricates field values to bypass validation. For fields not included in the submitted update, the database value is used.

### See Also

- [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria)
- [Validator.passWhen](#attr-validatorpasswhen)
- [Validator.failWhen](#attr-validatorfailwhen)

**Flags**: IRA

---
## Attr: Validator.serverCondition

### Description
For validators of type "serverCustom" only: a scriptlet in any supported JSR223 scripting language which is run in order to see if validation passes. For example:

```
     <validator type="serverCustom">
         <serverCondition language="groovy"><![CDATA[
             value < dataSources.StockItem.fetchById(record.itemId).quantity
         ]]></serverCondition>
     </validator>
 
```
The scriptlet should return a boolean true or false value - failing to return a value will be considered a false result (validator failed). If your expression is syntactically invalid, an exception is thrown and the error message is displayed in the client.

See [serverScript](../kb_topics/serverScript.md#kb-topic-server-scripting) for general information on Server Scripting and JSR223, and [velocitySupport](../kb_topics/velocitySupport.md#kb-topic-velocity-context-variables) for general information on Velocity support, and also see below for special rules for Velocity.

**Available variables** The following variables are available in a `serverCondition`:

*   **dataSource** - The current DataSource
*   **record** - Other submitted values part of the same update
*   **value** - The value of the field
*   **validator** - The config of this validator, including all attributes declared on the `<validator>` tag, presented as a `Map`
*   **field** - The field (as a `DSField` object)

Note that "record" will contain only other values submitted at the same time, not the complete DataSource record. For most types of cross-field validation, you should fetch the current saved record using the server-side API DataSource.fetchById(). For example, in Velocity:
```
     $dataSource.fetchById($record.primaryKeyField).otherFieldName
 
```
Note that, while a DSRequest provides dsRequest.oldValues, these values cannot be relied upon for a security check since they could be faked.

Server-side custom validators also have access to the standard set of context variables that come from the Servlet API. However, be aware that if you write conditions that depend upon these variables, you preclude your Validator from being used in the widest possible variety of circumstances; for example, in a command-line process. Rather, it will be tied to operating in the context of, say, an `HttpSession`.

Given the above caveat, the following context variables are also available:

*   **servletRequest** - The associated `HttpServletRequest`
*   **session** - The associated `HttpSession`
*   **httpParameters** - This variable gives you access to the parameters `Map` of the associated `HttpServletRequest`; it is an alternate form of `$servletRequest.getParameter`
*   **requestAttributes** - This variable gives you access to the attributes `Map` of the associated `HttpServletRequest`; it is an alternate form of `$servletRequest.getAttribute`
*   **sessionAttributes** - This variable gives you access to the attributes `Map` of the associated `HttpSession`; it is an alternate form of `$session.getAttribute`

**Special considerations for Velocity**

To return a true or false value in Velocity, you script can either be just an expression that returns a boolean value, or the result of evaluating the Velocity template can result in output of "true" or "false". All of the following are valid forms:

  `$value < 100     $util.contains($value, "some string")     $record.someField`(assuming that "someField" contains a boolean value)  `$value > $record.otherField`

For additional troubleshooting information when Velocity expressions aren't working as expected, set the log category org.apache.Velocity to DEBUG in log4j.isc.config.xml.

Because it's tricky to call arbitrary Java methods in Velocity, the following special objects are passed to Velocity for convenience:

*   **dataSources** - The list of all DataSources, accessible by name (so, for example, `$dataSources.supplyItem` refers to the `supplyItem` DataSource object).
*   **util** - A `com.isomorphic.util.DataTools` object, giving you access to all of that class's useful helper functions

**Note:** if your validation logic can be expressed as [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria), consider using [Validator.passWhen](#attr-validatorpasswhen) or [Validator.failWhen](#attr-validatorfailwhen) instead — these provide automatic client-side enforcement without any scripting.

**Flags**: IR

---
## Attr: Validator.checkComponentData

### Description
For a validator of type `"isUnique"` in a dataBoundComponent, under what circumstances should uniqueness checking be performed against the component's data set?

Only applies to validators within a [multiple dataArity](DataBoundComponent.md#attr-databoundcomponentdataarity) component like a ListGrid.

**Flags**: IR

---
## Attr: Validator.failWhen

### Description
Defines validation purely via criteria: the record is invalid when the criteria match. If the criteria match, the validator fails and returns [Validator.errorMessage](#attr-validatorerrormessage). Inverse of [Validator.passWhen](#attr-validatorpasswhen).

Supports the full [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria) syntax including references to the current user, operation type, and fields on related DataSources.

If the outermost criterion omits `fieldName`, it defaults to the field the validator is declared on (same shorthand as [Validator.passWhen](#attr-validatorpasswhen)).

```
 <validator errorMessage="Cannot use status 'Cancelled'">
   <failWhen fieldName="status" operator="equals"
             value="Cancelled"/>
 </validator>
 
```

### See Also

- [ServerDynamicCriteria](../reference_2.md#type-serverdynamiccriteria)
- [Validator.passWhen](#attr-validatorpasswhen)
- [Validator.applyWhen](#attr-validatorapplywhen)

**Flags**: IRA

---
## Attr: Validator.stopIfFalse

### Description
Normally, all validators defined for a field will be run [in the order in which they are defined](../reference.md#kb-topic-validatorexecution) even if one of the validators has already failed. However, if `stopIfFalse` is set, validation will not proceed beyond this validator if the check fails.

This is useful to prevent expensive validators from being run unnecessarily, or to allow custom validators that don't need to be robust about handling every conceivable type of value.

**Flags**: IR

---
## Attr: Validator.exclusive

### Description
When set to true, values that equal the specified [Validator.min](#attr-validatormin) or [Validator.max](#attr-validatormax) values will fail validation. When setting this property, consider also adding a [custom message](#attr-validatorerrormessage).

### See Also

- [Validator.min](#attr-validatormin)
- [Validator.max](#attr-validatormax)

**Flags**: IR

---
## Attr: Validator.expression

### Description
For validators that use a regular expression or conditional logic, this property specifies the expression to evaluate.

For [regexp](../reference.md#type-validatortype) validators, this should be a regular expression (as a string or RegExp object) that the value must match.

For [requiredIf](../reference.md#type-validatortype) validators, this should be a [stringMethod](../kb_topics/stringMethods.md#kb-topic-string-methods-overview) that returns `true` if the field should be required. The function receives four parameters: `item` (the form item), `validator` (the validator object), `value` (the field value), and `record` (the form values).

**Flags**: IR

---
## Attr: Validator.type

### Description
Type of the validator.

This can be one of the built-in [ValidatorType](../reference.md#type-validatortype), the string "custom" to define a custom validator, or the string "serverCustom" to define a server-only custom validator.

**Flags**: IR

---
## Attr: Validator.serverOnly

### Description
Indicates this validator runs on the server only.

**Flags**: IR

---
## Attr: Validator.clientOnly

### Description
Indicates this validator runs on the client only.

Normally, if the server is trying to run validators and finds a validator that it can't execute, for safety reasons validation is considered to have failed. Use this flag to explicitly mark a validator that only needs to run on the client.

**Flags**: IR

---
## Attr: Validator.condition

### Description
For a validator that is not a built-in [ValidatorType](../reference.md#type-validatortype), a [Callback](../reference.md#type-callback), function, or JavaScript expression to evaluate to see if this validator passes or fails.

Because the validator declaration itself is passed as a parameter to `condition()`, you can effectively parameterize the validator. For example, to create a validator that checks that the value is after a certain date:

```
 
     { type:"custom", afterDate:new Date(), 
       condition:"value.getTime() > validator.afterDate.getTime()" }
 
```
Reusable validators, like the above, can be registered as a standard validatorType by calling [Validator.addValidator](#classmethod-validatoraddvalidator).

Note that, if a field is declared with a builtin [FieldType](../reference_2.md#type-fieldtype), the value passed in will already have been converted to the specified type, if possible.

For the required parameters, see the documentation for [ValidatorConditionCallback](Callbacks.md#method-callbacksvalidatorconditioncallback).

**Flags**: IR

---
## Attr: Validator.min

### Description
Indicates the minimum value for range-based validators. By default, range-validators are inclusive, meaning that values that equal the `min` value will pass validation. To make a validator-range exclusive, and have equal values fail validation, set [validator.exclusive](#attr-validatorexclusive) to true and provide a [custom message](#attr-validatorerrormessage).

### See Also

- [Validator.max](#attr-validatormax)
- [Validator.exclusive](#attr-validatorexclusive)

**Flags**: IR

---
## Attr: Validator.serverObject

### Description
For validators of type "serverCustom" only, a [ServerObject](../reference_2.md#object-serverobject) declaration that allows the SmartClient Server to find a Java class via a variety of possible approaches, and call a method on it to perform validation.

The target object must implement a method whose first 4 arguments are: `Object value, Validator validator, String fieldName, Map record`

(`com.isomorphic.datasource.Validator` is a subclass of `Map` that represents a validator's configuration, and also provides APIs for implementing templated error messages).

You provide the name of the method to call by specifying [methodName](ServerObject.md#attr-serverobjectmethodname) as part of the serverObject declaration. If you do not specify a methodName, SmartClient expects to find a compliant method called "condition".

Additional arguments may be declared and are automatically supplied based on the declared argument type, via [DMI](../kb_topics/dmiOverview.md#kb-topic-direct-method-invocation). Available objects include:

*   **DataSource** - the DataSource where this validator is declared, an instance of com.isomorphic.datasource.DataSource or a subclass
*   **HttpServletRequest** - from standard Java servlets API
*   **HttpServletResponse** - from standard Java servlets API
*   **ServletContext** - from standard Java servlets API
*   **HttpSession** - from standard Java servlets API
*   **RequestContext** - an instance of com.isomorphic.servlet.RequestContext
*   **RPCManager** - the RPCManager associated with the transaction this validation is part of; an instance of com.isomorphic.rpc.RPCManager
*   **DSRequest** - the DSRequest this validation is part of; an instance of com.isomorphic.datasource.DSRequest
*   **DSField** - the datasource field which value is validated; an instance of com.isomorphic.datasource.DSField
*   **ValidationContext** - the context where value is validated; an instance of com.isomorphic.datasource.ValidationContext

Note that any servlet-related objects will not be available if your validator is run outside of the scope of an HTTP servlet request, such as a command-line process.

Note that "record" will contain only other values submitted at the same time, not the complete DataSource record. For most types of cross-field validation, you should fetch the current saved record. For example:

```
     final Map existingRecord = dataSource.fetchById(record);
 
```

**Note:** if your validation logic can be expressed as criteria, consider using [Validator.passWhen](#attr-validatorpasswhen) or [Validator.failWhen](#attr-validatorfailwhen) instead of a DMI call — these provide automatic client-side enforcement. Even if only part of your logic can be expressed as criteria, using [Validator.applyWhen](#attr-validatorapplywhen) to gate a `serverCustom` validator avoids the server call when the condition doesn't apply.

**Flags**: IR

---
## Attr: Validator.operationId

### Description
Applies only to the "isUnique" validator; allows you to name a specific [operation](DataSource_1.md#attr-datasourceoperationbindings) for the server-side uniqueness check. Ignored on the client.

**Flags**: IR

---
## Attr: Validator.max

### Description
Indicates the maximum value for range-based validators. By default, range-validators are inclusive, meaning that values that equal the `max` value will pass validation. To make a validator-range exclusive, and have equal values fail validation, set [validator.exclusive](#attr-validatorexclusive) to true and provide a [custom message](#attr-validatorerrormessage).

### See Also

- [Validator.min](#attr-validatormin)
- [Validator.exclusive](#attr-validatorexclusive)

**Flags**: IR

---
## Attr: Validator.resultingValue

### Description
To transform the incoming value that is validated into a different value or format set this property from [Validator.condition](#attr-validatorcondition) to the desired value.

**Flags**: IR

---
## Attr: Validator.precision

### Description
For validators of type "floatPrecision", the `precision` attribute specifies the maximum number of decimal places allowed. If the value has more decimal places than specified and [Validator.roundToPrecision](#attr-validatorroundtoprecision) is set, the value will be rounded to the specified precision and validation will pass; otherwise validation fails.

### See Also

- [ValidatorType](../reference.md#type-validatortype)

**Flags**: IR

---
## ClassMethod: Validator.create

### Description
A Validator shouldn't be created directly. Instead pass [Properties](../reference.md#type-properties) as each Validator in [FormItem.validators](FormItem.md#attr-formitemvalidators) or wherever a Validator is needed.

---
## ClassMethod: Validator.addValidatorDefinitions

### Description
Add several new validator types at once, as though [Validator.addValidatorDefinition](#classmethod-validatoraddvalidatordefinition) were called several times.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newDefinitions | [Object](../reference_2.md#type-object) | false | — | Set of validators to add. This parameter should be a JavaScript object where the property names are validator type names, and the property values are [ValidatorDefinition](../reference_2.md#object-validatordefinition)s. |

### Groups

- validation

### See Also

- [Validator.addValidatorDefinition](#classmethod-validatoraddvalidatordefinition)

**Flags**: A

---
## ClassMethod: Validator.addValidators

### Description
Add several new validator types at once, as though [Validator.addValidator](#classmethod-validatoraddvalidator) were called several times.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newValidators | [Object](../reference_2.md#type-object) | false | — | Set of validators to add. This parameter should be a JavaScript object where the property names are validator type names, and the property values are condition functions or expressions, for example:  
   `{type1:condition1, type2:condition2}`  
. |

### Groups

- validation

### See Also

- [Validator.addValidator](#classmethod-validatoraddvalidator)

**Flags**: A

---
## ClassMethod: Validator.addValidatorDefinition

### Description
Add a new validator type that can be specified as [Validator.type](#attr-validatortype) anywhere validators are declared, such as [DataSourceField.validators](DataSourceField.md#attr-datasourcefieldvalidators) or [FormItem.validators](FormItem.md#attr-formitemvalidators).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| type | [String](#type-string) | false | — | type name for the new validator |
| definition | [ValidatorDefinition](#type-validatordefinition) | false | — | the validator definition |

### Groups

- validation

### See Also

- [Validator.addValidatorDefinitions](#classmethod-validatoraddvalidatordefinitions)

**Flags**: A

---
## ClassMethod: Validator.addValidator

### Description
Add a new validator type that can be specified as [Validator.type](#attr-validatortype) anywhere validators are declared, such as [DataSourceField.validators](DataSourceField.md#attr-datasourcefieldvalidators) or [FormItem.validators](FormItem.md#attr-formitemvalidators).  
The `condition` argument should be a method of the same signature as [Validator.condition](#attr-validatorcondition).

This method is essentially a shortcut for building a [ValidatorDefinition](../reference_2.md#object-validatordefinition) object and passing that to [Validator.addValidatorDefinition](#classmethod-validatoraddvalidatordefinition)

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| type | [String](#type-string) | false | — | type name for the new validator |
| condition | [ValidatorConditionCallback](#type-validatorconditioncallback) | false | — | callback, function or expression to evaluate to determine whether validation was successful |

### Groups

- validation

### See Also

- [Validator.addValidators](#classmethod-validatoraddvalidators)

**Flags**: A

---
