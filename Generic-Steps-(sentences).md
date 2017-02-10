### Common

**/^user waits for ([0-9]+) seconds$/** : Force a sleep during the execution

**/^user stores the value '(.*)' in variable '(.*)'$/** : Store any value inside a custom variable for future uses

**/^user prints the message '(.*)' to console$/** Log the custom message to console

**/^user prints all variables to console$/** Log all current created variables to console

### Form

/^user fills '(.+)-(.+)' with '(.*)'$/ : Lets you to fill a field using the pattern `container-key`

/^user fills '(.+)-(.+)' by replacing text with '(.*)'$/ : Lets you to fill a field using the pattern `container-key`, but before that, it cleans the field

^user selects in combo '(.+)-(.+)' the option '(.+)'$/ : Lets you to select a value in combo element by the displayed text

/^user (checks|unchecks) the '(.+)-(.+)'$/ : Lets you to check or uncheck a check-box

/^user (accept|dismiss) the popup$/ : Let you to interact with popup.


