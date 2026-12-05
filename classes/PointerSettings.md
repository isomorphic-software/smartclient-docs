# PointerSettings Documentation

[← Back to API Index](../reference.md)

---

## Attr: PointerSettings.showShadow

### Description
By default, the pointer will show the same shadow as its parent canvas. Set `showShadow` to false to render the pointer without a shadow.

**Flags**: IR

---
## Attr: PointerSettings.cornerOffset

### Description
Specifies the amount of offset in pixels from the corner to position the pointer when [PointerSettings.snapTo](#attr-pointersettingssnapto) is TL, TR, BL or BR. This is useful for a canvas with a rounded corner.

If not specified, the offset is the canvas's CSS `border-radius` at that corner plus [PointerSettings.cornerMargin](#attr-pointersettingscornermargin), so the pointer attaches to the straight part of the edge.

**Flags**: IR

---
## Attr: PointerSettings.snapOffsetLeft

### Description
If [snapTo](#attr-pointersettingssnapto) is defined, this property can be used to specify an offset in px or percentage for the left coordinate of the pointer.

For example if `snapTo` is specified as `"L"` and `snapOffsetLeft` is set to 6, the pointer will be rendered 6px inside the left edge of the window. Alternatively if `snapTo` was set to `"R"`, a `snapOffsetLeft` value of -6 would cause the pointer to be rendered 6px inside the right edge of the window.

### Groups

- snapPositioning

### See Also

- [PointerSettings.snapTo](#attr-pointersettingssnapto)

**Flags**: IR

---
## Attr: PointerSettings.color

### Description
By default, the pointer will assume the same color as its parent canvas. Set this attribute to enforce a custom color for the pointer.

**Flags**: IR

---
## Attr: PointerSettings.cornerMargin

### Description
When [PointerSettings.cornerOffset](#attr-pointersettingscorneroffset) is not set and the canvas has a rounded corner next to the pointer, the number of pixels of straight edge kept between the end of the corner's curve and the pointer's base, so the pointer does not meet the curve exactly where it ends. Not used for a canvas with square corners.

**Flags**: IR

---
## Attr: PointerSettings.shadow

### Description
CSS `box-shadow` value used for the pointer's shadow. By default the pointer uses the shadow of its parent canvas. Only the first shadow of a comma-separated list is used.

**Flags**: IR

---
## Attr: PointerSettings.targetSnapTo

### Description
Specifies the position of the pointer into the target when [showing](Canvas_1.md#attr-canvasshowpointer). Accepts the same values as [PointerSettings.snapTo](#attr-pointersettingssnapto).

If not specified the center location on the appropriate edge is chosen to match up with the [PointerSettings.snapTo](#attr-pointersettingssnapto) value.

### Groups

- snapGridDragging

**Flags**: IR

---
## Attr: PointerSettings.targetOffsetTop

### Description
If [targetSnapTo](#attr-pointersettingstargetsnapto) is defined, this property can be used to specify an offset in px or percentage for the top coordinate of the pointer.

For example if `targetSnapTo` is specified as `"T"` and `targetOffsetTop` is set to 6, the pointer will be rendered 6px below the top edge of the pointer target canvas. Alternatively if `targetSnapTo` was set to `"B"`, a `targetOffsetTop` value of -6 would cause the pointer to be rendered 6px inside the bottom edge of the pointer target canvas.

Note that [PointerSettings.targetOffsetInto](#attr-pointersettingstargetoffsetinto) is likely more suitable for simple customizations.

### See Also

- [PointerSettings.targetSnapTo](#attr-pointersettingstargetsnapto)
- [PointerSettings.targetOffsetInto](#attr-pointersettingstargetoffsetinto)

**Flags**: IR

---
## Attr: PointerSettings.moveCanvas

### Description
If false, the canvas is not moved to line the pointer up with the [Canvas.pointerTarget](Canvas_1.md#attr-canvaspointertarget): the pointer is positioned relative to the canvas by [PointerSettings.snapTo](#attr-pointersettingssnapto) only. This is for applications that position the canvas themselves.

**Flags**: IR

---
## Attr: PointerSettings.snapOffsetTop

### Description
If [snapTo](#attr-pointersettingssnapto) is defined, this property can be used to specify an offset in px or percentage for the top coordinate of the pointer.

For example if `snapTo` is specified as `"T"` and `snapOffsetTop` is set to 6, the pointer will be rendered 6px below the top edge of the window. Alternatively if `snapTo` was set to `"B"`, a `snapOffsetTop` value of -6 would cause the pointer to be rendered 6px inside the bottom edge of the window.

### Groups

- snapPositioning

### See Also

- [PointerSettings.snapTo](#attr-pointersettingssnapto)

**Flags**: IR

---
## Attr: PointerSettings.edgeMargin

### Description
If set, and the canvas is positioned by a [Canvas.pointerTarget](Canvas_1.md#attr-canvaspointertarget), the canvas is kept on the page with at least this many pixels clear of the page edges. If the placement from [PointerSettings.snapTo](#attr-pointersettingssnapto) would not fit, the other sides of the canvas are tried (opposite side first), and if none fits the canvas slides along the pointer's edge while the pointer slides the other way to keep touching the target. If the pointer still cannot reach the target, it is hidden. If null, the canvas may extend off the page.

**Flags**: IR

---
## Attr: PointerSettings.borderWidth

### Description
Width in pixels of the outline drawn along the two outer edges of the pointer. By default this is the width of the parent canvas's CSS border on the edge the pointer attaches to; if there is none, the pointer is not outlined.

**Flags**: IR

---
## Attr: PointerSettings.snapTo

### Description
Specifies the position of the pointer when [showing](Canvas_1.md#attr-canvasshowpointer). Accepts similar values as [Canvas.snapTo](Canvas_1.md#attr-canvassnapto).

Possible basic values: TL, TR, LT, LB, RT, RB, BL, BR, R, L, B, T where B=Bottom, T=Top, L=Left, R=right. The first letter indicates the edge and the second optional letter indicates the placement along the edge.

In addition to the basic values above, two different basic values can be combined with a separating slash (/) to position the pointer between the two locations giving more precise control. For example, `BL/L` positions the pointer along the bottom edge halfway between the bottom-left and the bottom-center.

If [Canvas.showPointer](Canvas_1.md#attr-canvasshowpointer) is enabled and a [Canvas.pointerTarget](Canvas_1.md#attr-canvaspointertarget) is specified but `snapTo` is null, a reasonable location is calculated based on the location of the `pointerTarget`.

### Groups

- snapPositioning

**Flags**: IR

---
## Attr: PointerSettings.targetOffsetInto

### Description
If [targetSnapTo](#attr-pointersettingstargetsnapto) is defined, this property can be used to specify an offset in px or percentage for the coordinate of the pointer _into_ the [Canvas.pointerTarget](Canvas_1.md#attr-canvaspointertarget).

While [PointerSettings.targetOffsetLeft](#attr-pointersettingstargetoffsetleft) and [PointerSettings.targetOffsetTop](#attr-pointersettingstargetoffsettop) can be used to fine tune the pointer's target position the user must be aware of the orientation of the pointer. Instead, this property will be applied to the correct offset so that the pointer points inside (or outside if negative) the target.

For example if `targetSnapTo` is specified as `"L"` and `targetOffsetInto` is set to 6, the pointer will be rendered 6px inside the left edge of the position target.

### See Also

- [PointerSettings.targetSnapTo](#attr-pointersettingstargetsnapto)

**Flags**: IR

---
## Attr: PointerSettings.targetOffsetLeft

### Description
If [targetSnapTo](#attr-pointersettingstargetsnapto) is defined, this property can be used to specify an offset in px or percentage for the left coordinate of the pointer.

For example if `targetSnapTo` is specified as `"L"` and `targetOffsetLeft` is set to 6, the pointer will be rendered 6px inside the left edge of the pointer target canvas. Alternatively if `targetSnapTo` was set to `"R"`, a `targetOffsetLeft` value of -6 would cause the pointer to be rendered 6px inside the right edge of the pointer target canvas.

Note that [PointerSettings.targetOffsetInto](#attr-pointersettingstargetoffsetinto) is likely more suitable for simple customizations.

### See Also

- [PointerSettings.targetSnapTo](#attr-pointersettingstargetsnapto)
- [PointerSettings.targetOffsetInto](#attr-pointersettingstargetoffsetinto)

**Flags**: IR

---
## Attr: PointerSettings.overlap

### Description
Number of pixels the pointer's base extends over the parent canvas, covering the canvas's border where the two meet so that the join is seamless. Never less than the width of the border on the edge the pointer attaches to.

On a [Window](Window.md#class-window) the default is the width of that border, so that the pointer does not paint over the header or frame just inside it.

**Flags**: IR

---
## Attr: PointerSettings.borderColor

### Description
Color of the outline drawn along the two outer edges of the pointer. By default this is the color of the parent canvas's CSS border on the edge the pointer attaches to. The pointer's base is never outlined, so the pointer joins the canvas seamlessly.

**Flags**: IR

---
