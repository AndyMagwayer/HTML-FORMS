

## A URL field is not a GitHub-specific validator

The GitHub field in [index.html](index.html) uses `type="url"`, `required` and a GitHub-shaped placeholder, but no domain constraint. A syntactically valid fictional URL such as `https://example.com/` can satisfy the native URL check. If the exercise later requires GitHub profiles, distinguish URL validity from a separate allowed-host/path check using dummy examples only.
