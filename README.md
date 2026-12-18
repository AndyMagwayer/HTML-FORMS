# HTML-FORMS

Browser prototype. Source: [index.html](index.html).

## Label targets are case-sensitive

[index.html](index.html) uses `for="html"` and `for="css"` on two skill labels, but the associated checkbox IDs are `HTML` and `CSS`. Match the case before relying on the text as a click target. Test by clicking each skill name rather than only the checkbox itself.
