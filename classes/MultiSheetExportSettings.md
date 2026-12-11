# MultiSheetExportSettings Documentation

[← Back to API Index](../reference.md)

---

## Attr: MultiSheetExportSettings.includeHidden

### Description
By default only visible components are exported — the export captures the view the user is looking at. Set this to export hidden eligible components as well.

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.maxExportRows

### Description
Maximum rows a client-executed fetch may export. When a component's fetch would exceed it, the export is refused with [Canvas.exportRowLimitMessage](Canvas_1.md#attr-canvasexportrowlimitmessage) before any download begins. Fetches executed by the SmartClient Server are bounded by the server's own configured limit instead.

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.exportAllFields

### Description
Export every data field of each component's records, rather than only the columns the component shows: the DataSource's default binding plus the component's own fields — the [DataBoundComponent.useAllDataSourceFields](DataBoundComponent.md#attr-databoundcomponentusealldatasourcefields) rule — with every admitted field receiving the same name/ID pairing and valueMap treatment as the default export. Specifically:

*   a DataSource field that is not `hidden` exports (detail fields included), and a DataSource-hidden field exports only when the component's own fields specify it — specifying a field reveals it;
*   a component field declared `hidden:true` stays out, but a column the user merely hid at runtime is still a field of the component and exports;
*   `canExport:false` or `canView:false` fields never export;
*   a [DataSourceField.displayField](DataSourceField.md#attr-datasourcefielddisplayfield) sibling appears once, as its foreign key's name column, whatever its own `hidden` setting;
*   primary keys, and the foreign keys of exported related fields, join the [ID block](#attr-multisheetexportsettingsincludeidcolumns);
*   colliding titles are prefixed with their relationship ("Delivery Location Name"), so no sheet carries several columns with one title.

Off by default; the [export dialog](Canvas_1.md#method-canvasshowexportconfigdialog) offers it as a per-run checkbox. Aggregated components ignore the setting (their columns are the aggregation's), and scheduled and shared exports use the default.

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.title

### Description
Title shown on the workbook's cover sheet. When unset, falls back to [Canvas.exportDefaultTitle](Canvas_1.md#attr-canvasexportdefaulttitle).

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.callback

### Description
Fired once the export request has been submitted. The workbook downloads through the browser's file transport, which reports nothing back to the page, so this callback does not indicate the download has completed — only that it was initiated.

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.labels

### Description
Per-call overrides for the cover and caption label strings. Property names and defaults come from the corresponding canvas attributes — [Canvas.filtersAppliedTitle](Canvas_1.md#attr-canvasfiltersappliedtitle), [Canvas.filterConditionTitle](Canvas_1.md#attr-canvasfilterconditiontitle), [Canvas.filterAppliesToTitle](Canvas_1.md#attr-canvasfilterappliestotitle), [Canvas.allSheetsMessage](Canvas_1.md#attr-canvasallsheetsmessage), [Canvas.noFiltersAppliedMessage](Canvas_1.md#attr-canvasnofiltersappliedmessage), [Canvas.keyFiguresTitle](Canvas_1.md#attr-canvaskeyfigurestitle), [Canvas.keyFigureValueTitle](Canvas_1.md#attr-canvaskeyfigurevaluetitle), [Canvas.keyFigureCalculationTitle](Canvas_1.md#attr-canvaskeyfigurecalculationtitle), [Canvas.noKeyFigureDataMessage](Canvas_1.md#attr-canvasnokeyfiguredatamessage), [Canvas.asDisplayedMessage](Canvas_1.md#attr-canvasasdisplayedmessage) and [Canvas.asDisplayedPartialMessage](Canvas_1.md#attr-canvasasdisplayedpartialmessage); set those attributes instead to change the wording for every export.

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.exportFilename

### Description
Base name for the downloaded file (the `.xlsx` extension is appended). When unset, a filesystem-safe name is derived from [MultiSheetExportSettings.title](#attr-multisheetexportsettingstitle).

### Groups

- descendantDataExport

**Flags**: IR

---
## Attr: MultiSheetExportSettings.includeIDColumns

### Description
A grid sheet pairs every resolvable name with its underlying key: foreign keys export the related record's name under the field's own title, and the raw ids and codes form a block of columns at the right of the sheet — each displayed foreign key's id (titled "`<field title>` ID"), each valueMap field's stored code (titled "`<field title>` Code"), plus the record's primary key even when not displayed. Names are not unique, so these keys are what joins one sheet to another.

The block is on by default; set `includeIDColumns:false` to export only the readable columns. Charts control their equivalent raw-code column via [ChartExportSettings.includeCodes](ChartExportSettings.md#attr-chartexportsettingsincludecodes).

### Groups

- descendantDataExport

**Flags**: IR

---
