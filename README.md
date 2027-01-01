

## Required password fields are not a password policy

The practice password field in [index.html](index.html) declares only `type="password"` and `required`. It has no length or pattern constraint: even a one-character dummy entry satisfies its own required-field validity. If the exercise is extended, define the intended rules explicitly and test them with fictional values; masking the characters is a display feature, not a strength check.
