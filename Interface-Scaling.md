*From ChatGPT:*

### What’s happening

**On macOS:**

Illustrator’s CEP engine does not automatically scale your HTML panel to match the host UI scaling factor (the “UI Scaling” preference).
So if the user sets Illustrator’s UI to “Large” (e.g. 1.25, 1.5), your HTML panel stays at physical pixel size unless you manually adjust its size with:
```
var f = csInterface.getScaleFactor();
resizeContent(width / f, height / f);
```
So you must divide by the scale factor to keep the panel’s UI consistent.

**On Windows:**

Illustrator’s CEP runtime does apply the scaling factor automatically for you.
When you resize the panel with resizeContent(), you’re already working in logical points, not physical pixels — so dividing by the scale factor again is redundant and makes it the wrong size.

_In other words:_

- macOS: CEP does not auto-scale ➜ you must divide by the scale factor.
- Windows: CEP does auto-scale ➜ you must not divide.
