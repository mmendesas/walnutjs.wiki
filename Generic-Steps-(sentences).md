### Common

**`/^user waits for ([0-9]+) seconds$/`** : Force a sleep during the execution

**`/^user stores the value '(.*)' in variable '(.*)'$/`** : Store any value inside a custom variable for future uses

**`/^user stores the following list of variables$/`** : Store a list of any value inside a custom list of variables for future uses

**`/^user prints the message '(.*)' to console$/`** Log the custom message to console

**`/^user prints all variables to console$/`** : Log all current created variables to console

**`/^user stores the (TEXT|VALUE) from element '(.+)-(.+)' in variable '(.*)'$/`** : Stores the value or text from an element into a custom variable

### Form

**`/^user fills '(.+)-(.+)' with '(.*)'$/`** : Lets you to fill a field using the pattern `container-key`

**`/^user fills '(.+)-(.+)' by replacing text with '(.*)'$/`** : Lets you to fill a field using the pattern `container-key`, but before that, it cleans the field

**`/^user fills '(.+)-(.+)' by JS with '(.*)'$/`** : Lets you to fill a field using the pattern `container-key` by JS interaction (html element value)

**`/^user clicks on '(.+)-(.+)'$/`** : Lets you to clicks on an element using pattern `container-key`

**`/^user clicks by JS on '(.+)-(.+)'$/`** : Lets you to clicks on an element using pattern `container-key` by JS interaction (element.click())

**`/^user selects in combo '(.+)-(.+)' the option '(.+)'$/`** : Lets you to select a value in combo element by the displayed text

**`/^user (checks|unchecks) the '(.+)-(.+)'$/`** : Lets you to check or uncheck a check-box

**`/^user (accept|dismiss) the popup$/`** : Let you to interact with popup.


### Page
**`/^user navigates to '(.*)'$/`**: Lets user navigates to a page

**`/^user open url '(.*)' with user '(.*)' and pass '(.*)'$/`**: Lets user navigates to a page with basic authentication

**`/^user refreshes the page$/`**: refreshes the current page

**`/^user sees the '(.+)-(.+)' (enabled|disabled)$/`** : Lets user validate if element is enabled or disabled

**`/^user does not sees the '(.+)-(.+)' on the screen$/`** : Validate if element is not displayed in the screen

**`/^user highlights the '(.+)-(.+)' on the screen$/`**: Used for highlight element in page

**`/^user scrolls to '(.+)-(.+)'$/`**: Lets user to scroll to a element in page

**`/^user scrolls (right|left|up|down) '([0-9]+)' times'$/`** : Lets user to scroll in a specific direction for a specific times

**`/^the '(.+)-(.+)' has text (equals to|not equals to|which contains|which not contains) '(.*)'$/`** : Lets user to validate the text of an element in the screen

**`/^the '(.+)-(.+)' has value (equals to|not equals to|which contains|which not contains) '(.*)'$/`** : Lets user to validate the value of an element in the screen
