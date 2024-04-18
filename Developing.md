## Troubleshooting failures while developing

#### `model "\"tf-secret-test\"" not found`

A double quotes string as not found is usually caused by using types.String.String() rather than types.String.StringValue(). The String() method returns the string with `fmt.Sprintf("%q", s.value)` while StringValue() returns `return s.value`. The juju provider also used `%q` to print what was not found, thus the double quotes.