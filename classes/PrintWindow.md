# PrintWindow Documentation

[← Back to API Index](../reference.md)

---

## Class: PrintWindow

*Inherits from:* [Window](Window.md#class-window)

### Description
Subclass of [Window](Window.md#class-window) used for displaying a printable view. Includes a "Print" button header control to trigger printing of content.

### Groups

- printing

---
## Attr: PrintWindow.printButtonTitle

### Description
Title for the print button

### Groups

- i18nMessages

**Flags**: IRW

---
## Attr: PrintWindow.title

### Description
Title for the print window

### Groups

- i18nMessages

**Flags**: IRW

---
## Attr: PrintWindow.externalStylesheet

### Description
Setting this property will cause the specified stylesheet to be loaded in this window's printable HTML frame.

The stylesheet should be specified as a URL to load.

**Flags**: IRWA

---
## Method: PrintWindow.setPrintButtonTitle

### Description
Setter for title for the print button

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| printButtonTitle | [String](#type-string) | false | — | new title for the print button |

---
