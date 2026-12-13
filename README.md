# HTML constraint-validation exercise

In [index.html](index.html), try submitting with an empty required field, a malformed email, then a URL without a scheme. The browser should block those invalid cases. Use invented values only.

Notice the difference between numeric and text fields: `minlength` and `maxlength` do not enforce a phone-number length on `type="number"`. The gender controls share a radio group, while the skill checkboxes are independent. This is a markup exercise with no sign-up backend.
