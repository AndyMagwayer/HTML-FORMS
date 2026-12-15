## Know what the browser actually validates

The form marks the inputs `required`. The name field uses `minlength`, and the email field uses `type="email"`. The phone field is `type="number"`; HTML does not enforce `minlength` or `maxlength` for a number input. Test with dummy entries and do not treat the current fields as phone-number validation.

**Source to inspect:** [`index.html`](index.html).

