# Canvas Documentation (Part 2 of 2)

[← Back to API Index](../reference.md)

---

## Method: Canvas.getPointerApex

### Description
Returns the page coordinates `[left, top]` of the tip of the pointer, or null if there is no pointer.

### Returns

`[Array of int](#type-array-of-int)` — the pointer's tip

---
## Method: Canvas.setDataPath

### Description
Setter for the [Canvas.dataPath](Canvas_1.md#attr-canvasdatapath) attribute. This method may be called directly at runtime to set the dataPath on a component, and will also be re-run automatically whenever a canvas' parent changes due to a call to addChild(). This method handles automatically binding the component to the appropriate valuesManager if necessary.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| dataPath | [DataPath](../reference_2.md#type-datapath) | false | — | new dataPath |

---
## Method: Canvas.getSnapEdge

### Description
Return the snapEdge value of this object

### Returns

`[String](#type-string)` — snapEdge

### Groups

- snapPositioning

---
## Method: Canvas.setHtmlPosition

### Description
Setter for the [Canvas.htmlPosition](Canvas_1.md#attr-canvashtmlposition).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| element | [DrawPosition](../reference_2.md#type-drawposition) | false | — | New htmlPosition for this canvas |

### Groups

- htmlElement

---
## Method: Canvas.print

### Description
Generate and show a [PrintWindow](PrintWindow.md#class-printwindow) containing a [PrintCanvas](PrintCanvas.md#class-printcanvas) showing a printable view of this component.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| printProperties | [PrintProperties](#type-printproperties) | true | — | PrintProperties object for customizing the print HTML output |
| printWindowProperties | [PrintWindow Properties](#type-printwindow-properties) | true | — | Properties to apply to the generated print window. |
| callback | [Callback](../reference.md#type-callback) | true | — | callback to fire when the print preview canvas has been populated with the printable HTML. This callback takes 2 parameters: `printPreview` - a pointer to the generated print canvas shown in the body of the print window. `printWindow` - a pointer to the generated print window and |

### Groups

- printing

### See Also

- [Canvas.showPrintPreview](Canvas.md#classmethod-canvasshowprintpreview)

---
## Method: Canvas.intersects

### Description
Returns true if the rectangles of this widget and the specified widget overlap.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| other | [Canvas](#type-canvas) | false | — | other canvas to test for intersection |

### Returns

`[Boolean](#type-boolean)` — true if this canvas intersects other; false otherwise

### Groups

- positioning

---
## Method: Canvas.adaptHeightBy

### Description
See [Canvas.canAdaptWidth](Canvas_1.md#attr-canvascanadaptwidth).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| pixelDifference | [Integer](../reference_2.md#type-integer) | false | — | surplus (if positive) or overflow (if negative) |
| unadaptedHeight | [Integer](../reference_2.md#type-integer) | false | — | height of member currently assumed by parent layout |

### Returns

`[Integer](../reference_2.md#type-integer)` — sizeDelta

---
## Method: Canvas.drawn

### Description
Notification method fired when a canvas has been drawn into the page.

---
## Method: Canvas.setMinWidth

### Description
Resizes the widget horizontally if required to satisfy the specified [Canvas.minWidth](Canvas_1.md#attr-canvasminwidth).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| width | [number](#type-number) | false | — | new minimum width |

### Groups

- sizing

---
## Method: Canvas.setShowShadow

### Description
Method to update [Canvas.showShadow](Canvas_1.md#attr-canvasshowshadow).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| showShadow | [boolean](../reference.md#type-boolean) | false | — | true if the shadow should be visible false if not |

### Groups

- shadow

---
## Method: Canvas.pointerPositioned

### Description
Notification fired each time the pointer is positioned. Does nothing by default.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| edge | [String](#type-string) | false | — | the edge of this canvas the pointer is on: "T", "B", "L" or "R" |
| pointerRect | [Array of int](#type-array-of-int) | false | — | the pointer's page rectangle, see [Canvas.getPointerRect](Canvas_1.md#method-canvasgetpointerrect) |

---
## Method: Canvas.dragResizeStart

### Description
Executed when resize dragging first starts. No default implementation. Create this handler to set things up for the drag resize.

### Returns

`[Boolean](#type-boolean)` — false to cancel the drag reposition action

### Groups

- widgetEvents

### See Also

- [Canvas.getOffsetX](Canvas_1.md#method-canvasgetoffsetx)
- [Canvas.getOffsetY](Canvas_1.md#method-canvasgetoffsety)

**Flags**: A

---
## Method: Canvas.getParentCanvas

### Description
Returns the parent of this canvas, if any.

See [containment](../kb_topics/containment.md#kb-topic-component-containment-and-hierarchy) for an overview of parent/child relationships.

### Returns

`[Canvas](#type-canvas)` — the parent canvas, null if none exists.

### Groups

- containment

---
## Method: Canvas.setBackgroundImage

### Description
Sets the background to an image file given by newImage. This URL should be given as a string relative to the image directory for the page (./images by default).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newImage | [SCImgURL](../reference_2.md#type-scimgurl) | false | — | new URL (local to Page image directory) for background image |

### Groups

- appearance

---
## Method: Canvas.getEvents

### Description
Returns all Actions and Workflows defined on event handler properties of this canvas and all descendant canvases, including [FormItems](FormItem.md#class-formitem) within [DynamicForms](DynamicForm.md#class-dynamicform). Each returned record identifies the source component, the event handler name, and the Action or Workflow definition.

This method walks the canvas tree rooted at this component and inspects every registered [StringMethod](../reference_2.md#type-stringmethod) property for an attached Action or Workflow. For DynamicForms, FormItem event handlers (such as ButtonItem.click or FormItem.changed) are also scanned, since FormItems store their own handlers separately from the canvas tree. Screen-global [workflows](Canvas_1.md#attr-canvasworkflows) are also included.

Destroyed components are automatically excluded since they are removed from the canvas tree; changes via [setProperties()](Class.md#method-classsetproperties) are reflected immediately because current property values are read on each call.

### Returns

`[Array of Object](#type-array-of-object)` — array of records with properties:

*   `source` ([Canvas](Canvas_1.md#class-canvas) or [FormItem](FormItem.md#class-formitem)) - the component that owns the event handler
*   `eventName` (String) - the name of the event handler property (e.g. "click")
*   `event` (Object) - the Action or Workflow definition (the original expression passed to the event handler)

---
## Method: Canvas.getInnerWidth

### Description
Returns the amount of space available for absolutely positioned child widget(s) or absolutely positioned HTML content, without introducing clipping, scrolling or overflow.

This is the space within the viewport of the widget (including padding, but excluding margins, borders or scrollbars) rendered at its specified size.

See [gettingCanvasSize](../kb_topics/gettingCanvasSize.md#kb-topic-determining-the-size-of-a-drawn-canvas)

### Returns

`[number](#type-number)` — inner width of the widget in pixels

### Groups

- sizing

### See Also

- [Canvas.getInnerHeight](Canvas_1.md#method-canvasgetinnerheight)
- [Canvas.getInnerContentHeight](Canvas_1.md#method-canvasgetinnercontentheight)
- [Canvas.getInnerContentWidth](#method-canvasgetinnercontentwidth)

**Flags**: A

---
## Method: Canvas.setLeavePageSpace

### Description
Setter for [leavePageSpace](Canvas_1.md#attr-canvasleavepagespace).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newPageSpace | [Integer](../reference_2.md#type-integer) | false | — | new value for `leavePageSpace`. |

### Groups

- positioning

**Flags**: A

---
## Method: Canvas.updateHover

### Description
If this canvas is currently showing a hover (see [Canvas.handleHover](Canvas_1.md#method-canvashandlehover)), this method can be called to update the HTML contents of the hover. Has no effect if this widget is showing [hover-components instead of simple HTML](Canvas_1.md#attr-canvasshowhovercomponents), or if the hover canvas is not showing for this widget.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| hoverHTML | [String](#type-string) | true | — | Option to specify new HTML for the hover. If not passed, the result of [this.getHoverHTML()](Canvas_1.md#method-canvasgethoverhtml) will be used instead. Note that if the hover HTML is empty the hover will be hidden. |

### Groups

- hovers

**Flags**: A

---
## Method: Canvas.keyDown

### Description
Executed when a key is pressed on a focusable widget ([Canvas.canFocus](Canvas_1.md#attr-canvascanfocus): true).

Use [EventHandler.getKey](EventHandler.md#classmethod-eventhandlergetkey) to find out the [keyName](../reference_2.md#type-keyname) of the key that was pressed, and use [EventHandler.shiftKeyDown](EventHandler.md#classmethod-eventhandlershiftkeydown) and related functions to determine whether modifier keys were down.

### Returns

`[Boolean](#type-boolean)` — false to prevent this event from bubbling to this widget's parent, true or undefined to bubble.

### Groups

- widgetEvents

### See Also

- [Canvas.canFocus](Canvas_1.md#attr-canvascanfocus)

**Flags**: A

---
## Method: Canvas.removePeer

### Description
Remove a peer from this Canvas

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| peer | [Canvas](#type-canvas) | false | — | Peer to be removed from this canvas |
| name | [String](#type-string) | true | — | If this peer was assigned a name when added via addPeer(), it should be passed in here to ensure no reference is kept to the peer |

### Groups

- containment

---
## Method: Canvas.moved

### Description
Notification method fired when this component is explicitly moved. Note that a component's position on the screen may also changed due to an ancestor being moved. The [Canvas.parentMoved](Canvas_1.md#method-canvasparentmoved) method provides a notification entry point to catch that case as well.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| deltaX | [int](../reference.md#type-int) | false | — | horizontal difference between current and previous position |
| deltaY | [int](../reference.md#type-int) | false | — | vertical difference between current and previous position |

---
## Method: Canvas.addChild

### Description
Adds newChild as a child of this widget, set up a named object reference (i.e., this\[name\]) to the new widget if name argument is provided, and draw the child if this widget has been drawn already.

If newChild has a parent it will be removed from it. If it has a master, it will be detached from it if the master is a child of a different parent. If newChild has peers, they'll be added to this widget as children as well.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newChild | [Canvas](#type-canvas) | false | — | new child canvas to add |
| name | [String](#type-string) | true | — | name to assign to child (eg: this\[name\] == child) |
| autoDraw | [Boolean](#type-boolean) | true | — | if false, child will not automatically be drawn (only for advanced use) |

### Returns

`[Canvas](#type-canvas)` — the new child, or null if it couldn't be added

### Groups

- containment

---
## Method: Canvas.mouseUp

### Description
Executed when the left mouse is released on this widget. No default implementation.

### Returns

`[Boolean](#type-boolean)` — false to prevent this event from bubbling to this widget's parent, true or undefined to bubble.

### Groups

- widgetEvents

### See Also

- [Canvas.getOffsetX](Canvas_1.md#method-canvasgetoffsetx)
- [Canvas.getOffsetY](Canvas_1.md#method-canvasgetoffsety)

**Flags**: A

---
## Method: Canvas.setPageLeft

### Description
Set the page-relative left coordinate of this widget.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| left | [number](#type-number) | false | — | new left coordinate in pixels |

### Groups

- positioning

---
## Method: Canvas.addSnapAlignCandidate

### Description
Add a candidate to [Canvas.snapAlignCandidates](Canvas_1.md#attr-canvassnapaligncandidates). Duplicates are automatically avoided.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newCandidate | [Canvas](#type-canvas) | false | — | — |

---
## Method: Canvas.isDirty

### Description
Returns whether a canvas is waiting to be redrawn. Will return true if [Canvas.markForRedraw](Canvas_1.md#method-canvasmarkforredraw) has been called, but this canvas has not yet been redrawn.

### Returns

`[Boolean](#type-boolean)` — true is this canvas needs to be redrawn; false otherwise

### Groups

- drawing

**Flags**: A

---
## Method: Canvas.mouseOver

### Description
Executed when mouse enters this widget. No default implementation.

### Returns

`[Boolean](#type-boolean)` — false to prevent this event from bubbling to this widget's parent, true or undefined to bubble.

### Groups

- widgetEvents

### See Also

- [Canvas.getOffsetX](Canvas_1.md#method-canvasgetoffsetx)
- [Canvas.getOffsetY](Canvas_1.md#method-canvasgetoffsety)

**Flags**: A

---
## Method: Canvas.init

### Description
This method performs some basic initialization common to all UI components. To do custom UI component initialization, you should generally override [Canvas.initComplete](Canvas_1.md#method-canvasinitcomplete) or [Canvas.initWidget](Canvas_1.md#method-canvasinitwidget). This method does the following, in order:

*   Sets up a global reference to this instance as described in [Canvas.ID](Canvas_1.md#attr-canvasid).
*   Ensures certain numeric properties have numeric values (e.g. width, height, padding, margin)
*   Ensures [Canvas.children](Canvas_1.md#attr-canvaschildren) and [Canvas.peers](Canvas_1.md#attr-canvaspeers) are Arrays.
*   Calls [Canvas.initWidget](Canvas_1.md#method-canvasinitwidget) - typically implemented at the class level to perform standard initialization for Canvas subclasses.
*   Calls [Canvas.initComplete](Canvas_1.md#method-canvasinitcomplete) - typically implemented to perform custom initialization at the instance level.
*   Creates [edges](Canvas_1.md#attr-canvasshowedges) and [shadow](Canvas_1.md#attr-canvasshowshadow), if so configured.
*   Calls [Canvas.draw](Canvas_1.md#method-canvasdraw) if [Canvas.autoDraw](Canvas_1.md#attr-canvasautodraw) is set on instance or globally.

Unless you're in an advanced scenario where you need to inject code before the above logic executes, place your initialization logic in intComplete or initWidget() rather than init(). If you do decided to override this method, you must call the superclass implementation like so:
```
    this.Super("init", arguments);
 
```

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| arguments 0-N | [Any](#type-any) | true | — | All arguments initially passed to [Class.create](Class.md#classmethod-classcreate) |

**Flags**: A

---
## Method: Canvas.setHeight

### Description
Resizes the widget vertically to the specified height (moves the bottom side of the widget). The height parameter can be expressed as a percentage of viewport size or as the number of pixels.

NOTE: if you're setting multiple coordinates, use resizeTo() or setRect() instead

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| height | [Number](#type-number)|[String](#type-string) | false | — | new height |

### Groups

- sizing

---
## Method: Canvas.getPageLeft

### Description
Returns the page-relative left coordinate of the widget on the page, in pixels.

### Returns

`[number](#type-number)` — global left coordinate

### Groups

- positioning

**Flags**: A

---
## Method: Canvas.moveAbove

### Description
Puts this widget just above the specified widget in the stacking order, so it appears in front of the specified widget if both widgets have the same parent.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| canvas | [Canvas](#type-canvas) | false | — | canvas to move above |

### Groups

- zIndex

---
## Method: Canvas.getVisibleHeight

### Description
Return the visible height of the Canvas.

See [gettingCanvasSize](../kb_topics/gettingCanvasSize.md#kb-topic-determining-the-size-of-a-drawn-canvas)

### Returns

`[number](#type-number)` — visible height in pixels

### Groups

- sizing

**Flags**: A

---
## Method: Canvas.getInnerContentWidth

### Description
Returns the amount of space available for interior content (or relatively positioned child widget(s)) without introducing clipping, scrolling or overflow.  
This is the space within the viewport of the widget (not including padding, and excluding margins, borders or scrollbars) rendered at its specified size.

See [gettingCanvasSize](../kb_topics/gettingCanvasSize.md#kb-topic-determining-the-size-of-a-drawn-canvas)

### Returns

`[number](#type-number)` — inner height of the widget in pixels

### Groups

- sizing

### See Also

- [Canvas.getInnerContentHeight](Canvas_1.md#method-canvasgetinnercontentheight)
- [Canvas.getInnerHeight](Canvas_1.md#method-canvasgetinnerheight)
- [Canvas.getInnerWidth](#method-canvasgetinnerwidth)

**Flags**: A

---
## Method: Canvas.visibleAtPoint

### Description
Does this widget contain the specified global (x,y) coordinates, and have no other widgets also at the specified position, obscuring this one? This is commonly used for (for example) drag and drop interactions.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| x | [number](#type-number) | false | — | GLOBAL x-coordinate |
| y | [number](#type-number) | false | — | GLOBAL y-coordinate |
| withinViewport | [boolean](../reference.md#type-boolean) | true | — | point lies within our viewport rather than just our drawn area |
| ignoreWidgets | [Canvas](#type-canvas) | true | — | If passed ignore widget(s), do not check whether those widgets occludes this one. |
| upToParent | [Canvas](#type-canvas) | true | — | If passed, only check for siblings occluding the component up as far as the specified parent widget. |

### Returns

`[boolean](../reference.md#type-boolean)` — true if this object contains the specified point; false otherwise

### Groups

- positioning

**Flags**: A

---
## Method: Canvas.removeChild

### Description
Remove a child from this parent.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| child | [Canvas](#type-canvas) | false | — | Child canvas to remove from this parent. |
| name | [String](#type-string) | true | — | If the child canvas was assigned a name when added via addChild(), it should be passed in here to ensure no reference is kept to the child |

### Groups

- containment

---
## Method: Canvas.getAriaHandleID

### Description
Returns the DOM ID for the main element for this canvas which will have ARIA [role](Canvas_1.md#attr-canvasariarole) and [attributes](Canvas_1.md#attr-canvasariastate) applied to it. This can be useful when applying [custom aria state attributes](Canvas_1.md#attr-canvasariastate) which need to refer to the DOM handle of another canvas, such as [aria-controls](https://www.w3.org/TR/2017/REC-wai-aria-1.1-20171214/#aria-controls).

Note that we do not recommend using this ID to identify the element in the DOM for integration with automated testing tools. The [AutoTest.getLocator](AutoTest.md#classmethod-autotestgetlocator) and [AutoTest.getElement](AutoTest.md#classmethod-autotestgetelement) APIs should be used instead. These locators are much finer grained - they allow developers to identify sub-elements within the widget handle that map to specific logical SmartClient objects (for example FormItem Icons within a DynamicForm). They are also more stable - AutoTest locators are able to reliably identify components based on their position in the application hierarchy and other context, while the DOM element IDs are not guaranteed not to change across page reloads.

### Returns

`[String](#type-string)` — ID written into the DOM element for this component

**Flags**: A

---
## Method: Canvas.deparent

### Description
Remove this canvas from its parent if it has one.

### Groups

- containment

---
## Method: Canvas.setSnapTo

### Description
Set the snapTo property of this canvas, and handle repositioning.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| snapTo | [String](#type-string) | false | — | new snapTo value |

### Groups

- snapGridDragging

---
## Method: Canvas.setLeft

### Description
Set the left coordinate of this object, relative to its enclosing context, in pixels. NOTE: if you're setting multiple coordinates, use setRect(), moveTo() or resizeTo() instead

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| left | [Number](#type-number)|[String](#type-string) | false | — | new left coordinate |

### Groups

- positioning

---
## Method: Canvas.setOverflow

### Description
Update the [overflow](Canvas_1.md#attr-canvasoverflow) of a Canvas after it has been created.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newOverflow | [Overflow](../reference.md#type-overflow) | false | — | New overflow value. |

### Groups

- positioning
- sizing
- sizing

**Flags**: A

---
## Method: Canvas.setPadding

### Description
Set the CSS padding of this component, in pixels. Padding provides space between the border and the component's contents.

This property sets the same thickness of padding on every side. Differing per-side padding can be set in a CSS style and applied via [Canvas.styleName](Canvas_1.md#attr-canvasstylename).

While grouped, updates [Canvas.groupPadding](Canvas_1.md#attr-canvasgrouppadding) and applies it immediately, preserving the saved ungrouped padding described by [Canvas.padding](Canvas_1.md#attr-canvaspadding). Passing null clears the explicit padding, allowing [Canvas.styleName](Canvas_1.md#attr-canvasstylename) to apply.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| newPadding | [number](#type-number) | false | — | new padding in pixels |

### Groups

- appearance

---
## Method: Canvas.doValueDictation

### Description
If [Canvas.supportsVoiceCommands](Canvas_1.md#method-canvassupportsvoicecommands) returns true, this method may be implemented to deal with transcriptions recorded while this Canvas has focus.

If focus is in this canvas when the user double-taps the [voice-key](VoiceAssist.md#classattr-voiceassistvoicekey), records some speech and double-taps again, this method is invoked with the final dictated-text, allowing the canvas to display it or process it in some way, such as saving it to a database or providing it to an AI for processing.

Note that, if the canvas has a `setValue` method, the transcription will be applied automatically and interactively as the user speaks. If that functionality suits your needs, there is no need to implement this method.

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| text | [String](#type-string) | false | — | the final text as spoken by the user |

---
## Method: Canvas.getScrollBottom

### Description
Returns the scrollTop required to scroll vertically to the end of this widget's content.

### Returns

`[int](../reference.md#type-int)` — scroll bottom coordinate

### Groups

- scrolling

---
## Method: Canvas.scrollToTop

### Description
Vertically scrolls the content of the widget to 0

### Groups

- scrolling

---
## Method: Canvas.setMinHeight

### Description
Resizes the widget vertically if required to satisfy the specified [Canvas.minHeight](Canvas_1.md#attr-canvasminheight).

### Parameters

| Name | Type | Optional | Default | Description |
|------|------|----------|---------|-------------|
| height | [number](#type-number) | false | — | new minimum height |

### Groups

- sizing

---
## Method: Canvas.getRect

### Description
Returns the coordinates of this object as an array in left, top, width, height order.

### Returns

`[Array of int](#type-array-of-int)` — coordinates as \[left, top, width, height\]

### Groups

- positioning
- sizing

---
