# HTML-FORMS

## Browser submission behavior

[index.html](index.html) uses a form with an empty `action` and no explicit `method`. This defaults to a GET submission to the current page, not a real registration service. At present the password input is unnamed, so it will not be serialized; adding a name without changing the submission design could put sensitive data into a URL.

Keep this exercise on dummy data. A real authentication form needs an appropriate server endpoint, POST over HTTPS, and server-side validation; the password input's masked appearance is not a security guarantee.
