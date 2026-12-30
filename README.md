

## Group related choices without relying on visual headings alone

[index.html](index.html) puts heading elements before the gender and skills controls. The headings do not semantically group the fields as a set. For an accessible form exercise use separate `fieldset` and `legend` elements, retaining each control's own label; test the announced group context during keyboard navigation with dummy values.
